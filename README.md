# RS POS: Desktop Retail POS for Windows

Retail point of sale for shops: sale, purchase, returns, quotations, stock, customers, suppliers, cash book, ledgers, expenses, cheques, salary and reports. It works offline on one Windows PC.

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
