# RS POS: Desktop Retail POS for Windows

Retail point of sale for shops: sale, purchase, returns, quotations, stock, customers, suppliers, cash book, ledgers, expenses, cheques, salary and reports. It works offline on one Windows PC.

## Who can use it

### <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/star.svg" width="16" height="16" alt=""> Best fit: ready out of the box

| Business | Why it fits |
|---|---|
| <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/mobile-screen.svg" width="16" height="16" alt=""> Mobile shops & accessories | IMEI numbers, make / model, barcode, sale returns, credit customers |
| <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/laptop.svg" width="16" height="16" alt=""> Computer, electronics & IT accessories | IMEI / serial, brand and model, quotations, returns |
| <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/wrench.svg" width="16" height="16" alt=""> Auto parts & spare parts | Make, model and **bin location** (rack number), thousands of items, mechanics on credit |
| <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/toolbox.svg" width="16" height="16" alt=""> Hardware, sanitary, electric & paint stores | Retail and wholesale rate, contractors on credit, bilty for goods sent out |
| <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/truck.svg" width="16" height="16" alt=""> Wholesalers & distributors | 5 price levels, credit limit and credit days, salesman targets, bilty / cargo, branches and stock transfer |

### <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/thumbs-up.svg" width="16" height="16" alt=""> Good fit: everyday buying and selling

- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/cart-shopping.svg" width="16" height="16" alt=""> General store, kiryana, mini mart: barcode, thermal receipt, hold bill, low stock alerts
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/pen.svg" width="16" height="16" alt=""> Stationery and book shops
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/pump-soap.svg" width="16" height="16" alt=""> Cosmetics shops
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/utensils.svg" width="16" height="16" alt=""> Crockery and household shops
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/gift.svg" width="16" height="16" alt=""> Gift and toy shops
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/receipt.svg" width="16" height="16" alt=""> Sales-tax registered shops: NTN, sales tax %, tax invoice

### <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/circle-xmark.svg" width="16" height="16" alt=""> Not covered yet

- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/pills.svg" width="16" height="16" alt=""> Pharmacy / medical store: no batch number and expiry date tracking yet
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/shirt.svg" width="16" height="16" alt=""> Garments and shoes: no size and colour variants yet
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/burger.svg" width="16" height="16" alt=""> Restaurant and cafe: no tables, kitchen orders (KOT) or recipes
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/hospital.svg" width="16" height="16" alt=""> Clinics, schools, salons and other service businesses: this is an inventory and sales system, not appointments

### <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/layer-group.svg" width="16" height="16" alt=""> Every business also gets

Cash book, customer and supplier ledgers, expenses, cheques, bank vouchers, employee salary, and alerts (money to receive, money to pay, low stock, salary due, cheques due) on screen, as Windows notifications and on WhatsApp.

## <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/download.svg" width="16" height="16" alt=""> Download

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

## <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/key.svg" width="16" height="16" alt=""> Licence

- The first time RS POS opens, enter your licence key or press **Start 7-day free trial** (the trial needs the internet once).
- **One key runs every PC of your shop**, as long as they use the same database.
- After that RS POS works offline. It only needs the internet once a month, so renewals reach it.
- Your licence, its end date and a **Move licence** button are in **File › License**. Moving to a new shop or a new main PC keeps the same end date.
- To buy or renew a key: WhatsApp https://wa.me/923435347417

## <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/cloud-arrow-down.svg" width="16" height="16" alt=""> Updates itself

From version 1.0.8 on, RS POS updates itself. When the PC is online it downloads the new version in the background, checks that the file is exactly the one we published, and installs it the next time RS POS opens.

- Your sales, stock, customers and accounts are not touched: only the program files change.
- A full backup of your data is made before every update. If the backup cannot be made, the update waits.
- No admin password, nothing to click. You can see the version and check by hand in **File › Settings › Updates**.

## <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/clock-rotate-left.svg" width="16" height="16" alt=""> Backup and restore

Open **File › Backup & Restore**.

- **Back up now** saves a full copy of your data in one click.
- **Automatic backup**: one backup a day, made when the software opens and refreshed each time it closes. The last 30 days are kept (you can change the number).
- **Second copy**: pick a folder on another drive, a USB drive or your Google Drive / OneDrive folder, and every backup is copied there too, so your data survives if the PC breaks.
- **Restore**: pick a backup from the list or from a file. A safety copy of the current data is made first, so a restore can be undone. Only the owner account (admin) can restore.
- **New PC**: install RS POS, sign in with `admin` / `1`, then Restore from a file and pick your backup.

## Needs

- Windows 10 or 11, 64-bit
- About 1 GB free disk space

## Where your data is kept

- Database: `C:\ProgramData\RS POS\db`
- Backups: `C:\ProgramData\RS POS\backup`

## <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/envelope.svg" width="16" height="16" alt=""> Let's Work Together

- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/brands/whatsapp.svg" width="16" height="16" alt=""> WhatsApp: https://wa.me/923435347417
- <img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/svgs/solid/envelope.svg" width="16" height="16" alt=""> Email: Contact@rameezscripts.com

Built by **Rameez Scripts** · https://rameezscripts.com
