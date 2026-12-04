# RS POS: Desktop Retail POS for Windows

Retail point of sale for shops: sale, purchase, returns, quotations, stock, customers, suppliers, cash book, ledgers, expenses, cheques, salary and reports. It works offline on one Windows PC.

## Who can use it

### Best fit: ready out of the box

| Business | Why it fits |
|---|---|
| 📱 Mobile shops & accessories | IMEI numbers, make / model, barcode, sale returns, credit customers |
| 💻 Computer, electronics & IT accessories | IMEI / serial, brand and model, quotations, returns |
| 🔧 Auto parts & spare parts | Make, model and **bin location** (rack number), thousands of items, mechanics on credit |
| 🔩 Hardware, sanitary, electric & paint stores | Retail and wholesale rate, contractors on credit, bilty for goods sent out |
| 🚚 Wholesalers & distributors | 5 price levels, credit limit and credit days, salesman targets, bilty / cargo, branches and stock transfer |

### Good fit: everyday buying and selling

- 🛒 General store, kiryana, mini mart: barcode, thermal receipt, hold bill, low stock alerts
- ✏️ Stationery and book shops
- 💄 Cosmetics shops
- 🍽️ Crockery and household shops
- 🎁 Gift and toy shops
- 🧾 Sales-tax registered shops: NTN, sales tax %, tax invoice

### Not covered yet

- 💊 Pharmacy / medical store: no batch number and expiry date tracking yet
- 👕 Garments and shoes: no size and colour variants yet
- 🍔 Restaurant and cafe: no tables, kitchen orders (KOT) or recipes
- 🏥 Clinics, schools, salons and other service businesses: this is an inventory and sales system, not appointments

### Every business also gets

Cash book, customer and supplier ledgers, expenses, cheques, bank vouchers, employee salary, and alerts (money to receive, money to pay, low stock, salary due, cheques due) on screen, as Windows notifications and on WhatsApp.

## Download

Go to **[Releases](../../releases/latest)** and download **`RS-POS-Setup-x.y.z.exe`**.

## Install (one file, nothing else to download)

1. Double-click `RS-POS-Setup-x.y.z.exe` and click **Yes** on the Windows prompt.
2. Click **Next** → **Install**. The installer adds everything the software needs by itself:
   - SQL Server LocalDB (the database engine)
   - Crystal Reports runtime (the print engine)
   - .NET Framework 4.8, only if your PC does not have it
3. Click **Finish**. RS POS starts.

The first start takes about a minute while the database is prepared. After that it opens in seconds.

**First login:** user `admin`, password `1`. Change it after you log in.

## Try it with sample data

Open **File › Settings › Demo data** and click **Add demo data**. It adds sample products, customers, suppliers, sales, purchases, vouchers, cheques and employees. Click **Delete demo data** to remove them again; anything you used in your own entries is kept.

## Needs

- Windows 10 or 11, 64-bit
- About 1 GB free disk space

## Where your data is kept

- Database: `C:\ProgramData\RS POS\db`
- Backups (made when you close the software): `C:\ProgramData\RS POS\backup`

## 📩 Let's Work Together

- 💬 WhatsApp: https://wa.me/923435347417
- 📧 Email: Contact@rameezscripts.com

Built by **Rameez Scripts** · https://rameezscripts.com
