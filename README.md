# erp-umkm-odoo20-4425210013
"""
ERP UMKM sederhana dengan struktur data meniru model Odoo (Website, Sales,
Purchase, Inventory, Akuntansi). Hanya memakai pustaka bawaan Python (sqlite3).

Jalankan:  python erp_umkm_odoo20.py
"""

import sqlite3

# ---------------------------------------------------------------------------
# 1. SKEMA BASIS DATA (PK = id, FK = REFERENCES)
# ---------------------------------------------------------------------------
SKEMA = """
CREATE TABLE res_partner (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    name          TEXT NOT NULL,
    partner_type  TEXT NOT NULL CHECK (partner_type IN ('customer', 'vendor'))
);

CREATE TABLE product_product (
    id                 INTEGER PRIMARY KEY AUTOINCREMENT,
    name               TEXT NOT NULL,
    list_price         REAL NOT NULL CHECK (list_price >= 0),      -- harga jual
    standard_price     REAL NOT NULL CHECK (standard_price >= 0),  -- harga beli
    qty_available      INTEGER NOT NULL DEFAULT 0 CHECK (qty_available >= 0),
    website_published  INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE sale_order (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    partner_id  INTEGER NOT NULL REFERENCES res_partner(id),
    origin      TEXT NOT NULL CHECK (origin IN ('website', 'manual')),
    state       TEXT NOT NULL DEFAULT 'draft' CHECK (state IN ('draft', 'sale'))
);

CREATE TABLE sale_order_line (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    order_id    INTEGER NOT NULL REFERENCES sale_order(id),
    product_id  INTEGER NOT NULL REFERENCES product_product(id),
    qty         INTEGER NOT NULL CHECK (qty > 0),
    price_unit  REAL NOT NULL
);

CREATE TABLE purchase_order (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    partner_id  INTEGER NOT NULL REFERENCES res_partner(id),
    state       TEXT NOT NULL DEFAULT 'draft' CHECK (state IN ('draft', 'purchase'))
);

CREATE TABLE purchase_order_line (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    order_id    INTEGER NOT NULL REFERENCES purchase_order(id),
    product_id  INTEGER NOT NULL REFERENCES product_product(id),
    qty         INTEGER NOT NULL CHECK (qty > 0),
    price_unit  REAL NOT NULL
);

CREATE TABLE stock_picking (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    picking_type  TEXT NOT NULL CHECK (picking_type IN ('incoming', 'outgoing')),
    partner_id    INTEGER NOT NULL REFERENCES res_partner(id),
    sale_id       INTEGER REFERENCES sale_order(id),
    purchase_id   INTEGER REFERENCES purchase_order(id),
    state         TEXT NOT NULL DEFAULT 'done'
);

CREATE TABLE stock_move (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    picking_id  INTEGER NOT NULL REFERENCES stock_picking(id),
    product_id  INTEGER NOT NULL REFERENCES product_product(id),
    qty         INTEGER NOT NULL CHECK (qty > 0)
);

CREATE TABLE account_move (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    move_type     TEXT NOT NULL CHECK (move_type IN ('out_invoice', 'in_invoice')),
    partner_id    INTEGER NOT NULL REFERENCES res_partner(id),
    sale_id       INTEGER REFERENCES sale_order(id),
    purchase_id   INTEGER REFERENCES purchase_order(id),
    amount_total  REAL NOT NULL,
    cogs_total    REAL NOT NULL DEFAULT 0,  -- harga pokok barang terjual
    state         TEXT NOT NULL DEFAULT 'draft'
                  CHECK (state IN ('draft', 'posted', 'paid'))
);
"""


def buat_database(path=":memory:"):
    db = sqlite3.connect(path)
    db.row_factory = sqlite3.Row
    db.execute("PRAGMA foreign_keys = ON")
    db.executescript(SKEMA)
    return db


def tambah(db, tabel, **data):
    """INSERT satu baris, kembalikan id (primary key)."""
    kolom = ", ".join(data)
    tanda = ", ".join("?" * len(data))
    cur = db.execute(f"INSERT INTO {tabel} ({kolom}) VALUES ({tanda})",
                     tuple(data.values()))
    return cur.lastrowid


def produk(db, product_id):
    return db.execute("SELECT * FROM product_product WHERE id = ?",
                      (product_id,)).fetchone()


# ---------------------------------------------------------------------------
# 2. MODUL INVENTORY
# ---------------------------------------------------------------------------
def gerakkan_stok(db, tipe, partner_id, baris, sale_id=None, purchase_id=None):
    picking_id = tambah(db, "stock_picking", picking_type=tipe,
                        partner_id=partner_id, sale_id=sale_id,
                        purchase_id=purchase_id)
    for b in baris:
        p = produk(db, b["product_id"])
        arah = 1 if tipe == "incoming" else -1
        stok_baru = p["qty_available"] + arah * b["qty"]
        if stok_baru < 0:
            raise ValueError(f"Stok {p['name']} tidak cukup "
                             f"(ada {p['qty_available']}, diminta {b['qty']})")
        db.execute("UPDATE product_product SET qty_available = ? WHERE id = ?",
                   (stok_baru, p["id"]))
        tambah(db, "stock_move", picking_id=picking_id,
               product_id=p["id"], qty=b["qty"])


# ---------------------------------------------------------------------------
# 3. MODUL SALES & WEBSITE
# ---------------------------------------------------------------------------
def buat_quotation(db, partner_id, items, origin="manual"):
    """items = [(product_id, qty), ...]"""
    with db:  # transaksi: semua tersimpan, atau semua batal
        order_id = tambah(db, "sale_order", partner_id=partner_id, origin=origin)
        for product_id, qty in items:
            tambah(db, "sale_order_line", order_id=order_id,
                   product_id=product_id, qty=qty,
                   price_unit=produk(db, product_id)["list_price"])
    return order_id


def konfirmasi_sales(db, order_id):
    """Quotation -> Sales Order: stok keluar + Customer Invoice."""
    with db:
        order = db.execute("SELECT * FROM sale_order WHERE id = ?",
                           (order_id,)).fetchone()
        if order["state"] != "draft":
            raise ValueError("Order sudah dikonfirmasi")
        baris = db.execute("SELECT * FROM sale_order_line WHERE order_id = ?",
                           (order_id,)).fetchall()
        gerakkan_stok(db, "outgoing", order["partner_id"], baris,
                      sale_id=order_id)
        total = sum(b["qty"] * b["price_unit"] for b in baris)
        hpp = sum(b["qty"] * produk(db, b["product_id"])["standard_price"]
                  for b in baris)
        db.execute("UPDATE sale_order SET state = 'sale' WHERE id = ?",
                   (order_id,))
        return tambah(db, "account_move", move_type="out_invoice",
                      partner_id=order["partner_id"], sale_id=order_id,
                      amount_total=total, cogs_total=hpp)


def katalog_website(db):
    return db.execute("SELECT * FROM product_product "
                      "WHERE website_published = 1").fetchall()


def pesan_dari_website(db, partner_id, items):
    terbit = {p["id"] for p in katalog_website(db)}
    if any(product_id not in terbit for product_id, _ in items):
        raise ValueError("Produk tidak tayang di website")
    order_id = buat_quotation(db, partner_id, items, origin="website")
    konfirmasi_sales(db, order_id)
    return order_id


# ---------------------------------------------------------------------------
# 4. MODUL PURCHASE
# ---------------------------------------------------------------------------
def buat_rfq(db, vendor_id, items):
    with db:
        order_id = tambah(db, "purchase_order", partner_id=vendor_id)
        for product_id, qty in items:
            tambah(db, "purchase_order_line", order_id=order_id,
                   product_id=product_id, qty=qty,
                   price_unit=produk(db, product_id)["standard_price"])
    return order_id


def konfirmasi_purchase(db, order_id):
    """RFQ -> Purchase Order: stok masuk + Vendor Bill."""
    with db:
        order = db.execute("SELECT * FROM purchase_order WHERE id = ?",
                           (order_id,)).fetchone()
        if order["state"] != "draft":
            raise ValueError("PO sudah dikonfirmasi")
        baris = db.execute("SELECT * FROM purchase_order_line WHERE order_id = ?",
                           (order_id,)).fetchall()
        gerakkan_stok(db, "incoming", order["partner_id"], baris,
                      purchase_id=order_id)
        total = sum(b["qty"] * b["price_unit"] for b in baris)
        db.execute("UPDATE purchase_order SET state = 'purchase' WHERE id = ?",
                   (order_id,))
        return tambah(db, "account_move", move_type="in_invoice",
                      partner_id=order["partner_id"], purchase_id=order_id,
                      amount_total=total)


# ---------------------------------------------------------------------------
# 5. MODUL AKUNTANSI
# ---------------------------------------------------------------------------
def ubah_status_faktur(db, move_id, status_baru):
    """Alur wajib: draft -> posted -> paid."""
    urutan = {"draft": "posted", "posted": "paid"}
    with db:
        m = db.execute("SELECT state FROM account_move WHERE id = ?",
                       (move_id,)).fetchone()
        if urutan.get(m["state"]) != status_baru:
            raise ValueError(f"Tidak bisa {m['state']} -> {status_baru}")
        db.execute("UPDATE account_move SET state = ? WHERE id = ?",
                   (status_baru, move_id))


def laporan_keuangan(db):
    def jumlah(sql):
        return db.execute(sql).fetchone()[0] or 0

    pendapatan = jumlah("SELECT SUM(amount_total) FROM account_move "
                        "WHERE move_type='out_invoice' AND state<>'draft'")
    hpp = jumlah("SELECT SUM(cogs_total) FROM account_move "
                 "WHERE move_type='out_invoice' AND state<>'draft'")
    kas_masuk = jumlah("SELECT SUM(amount_total) FROM account_move "
                       "WHERE move_type='out_invoice' AND state='paid'")
    kas_keluar = jumlah("SELECT SUM(amount_total) FROM account_move "
                        "WHERE move_type='in_invoice' AND state='paid'")
    return {"Pendapatan": pendapatan, "HPP": hpp,
            "Laba kotor": pendapatan - hpp,
            "Kas masuk": kas_masuk, "Kas keluar": kas_keluar,
            "Arus kas bersih": kas_masuk - kas_keluar}


# ---------------------------------------------------------------------------
# 6. SIMULASI END-TO-END
# ---------------------------------------------------------------------------
def cetak_stok(db, judul):
    print(f"\n--- {judul} ---")
    for p in db.execute("SELECT * FROM product_product"):
        print(f"  {p['name']:<18} stok: {p['qty_available']}")


def main():
    db = buat_database()
    with db:
        pelanggan = tambah(db, "res_partner", name="Budi (Pelanggan)",
                           partner_type="customer")
        vendor = tambah(db, "res_partner", name="CV Sumber Jaya",
                        partner_type="vendor")
        kopi = tambah(db, "product_product", name="Kopi Bubuk 250g",
                      list_price=35000, standard_price=22000,
                      website_published=1)
        teh = tambah(db, "product_product", name="Teh Celup",
                     list_price=12000, standard_price=8000,
                     website_published=1)
    cetak_stok(db, "STOK AWAL")

    # Purchase: stok bertambah + Vendor Bill
    po = buat_rfq(db, vendor, [(kopi, 20), (teh, 30)])
    bill = konfirmasi_purchase(db, po)
    cetak_stok(db, "SETELAH PURCHASE")

    # Website: stok berkurang + Customer Invoice
    pesan_dari_website(db, pelanggan, [(kopi, 3)])
    # Sales manual: Quotation -> Sales Order
    so = buat_quotation(db, pelanggan, [(teh, 5)])
    konfirmasi_sales(db, so)
    cetak_stok(db, "SETELAH PENJUALAN")

    # Validasi anti-stok minus
    print("\n--- UJI ANTI-STOK MINUS ---")
    try:
        pesan_dari_website(db, pelanggan, [(kopi, 999)])
    except ValueError as e:
        print(f"  Ditolak: {e}")

    # Akuntansi: draft -> posted -> paid
    for (move_id,) in db.execute("SELECT id FROM account_move").fetchall():
        ubah_status_faktur(db, move_id, "posted")
        ubah_status_faktur(db, move_id, "paid")

    print("\n--- DAFTAR FAKTUR / TAGIHAN ---")
    for m in db.execute("SELECT * FROM account_move"):
        jenis = ("Customer Invoice" if m["move_type"] == "out_invoice"
                 else "Vendor Bill")
        print(f"  #{m['id']} {jenis:<17} Rp{m['amount_total']:>10,.0f} "
              f"[{m['state']}]")

    print("\n--- LABA RUGI & ARUS KAS ---")
    for nama, nilai in laporan_keuangan(db).items():
        print(f"  {nama:<16} Rp{nilai:>10,.0f}")


if __name__ == "__main__":
    main()
