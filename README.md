🚀 FLIP-BUDDY

Smart Shipment Tracking & Delivery Performance Dashboard

<p align="center">
  <b>Smarter Tracking. Better Performance. Faster Operations.</b>
</p><p align="center">
  <img src="icon.svg" width="100" alt="Flip-Buddy Logo">
</p><p align="center">
  <img src="https://img.shields.io/badge/Project-FLIP--BUDDY-5B10E8?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Web%20%7C%20PWA-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Developer-Janki-purple?style=for-the-badge">
</p>---

📌 About The Project

FLIP-BUDDY is a smart and modern shipment tracking and delivery performance management platform designed for Flipkart hub operations.

The platform helps employees and administrators access shipment information, monitor delivery progress, track operational performance, and manage shipment records through a single dashboard.

Built with a modern glassmorphism interface, smooth animations, and a mobile-first design, FLIP-BUDDY aims to make daily shipment tracking simpler, faster, and more efficient.

✨ Key Features

📦 Smart Shipment Tracking

- Search shipments using the last 4 digits of Tracking ID.
- View complete shipment information.
- Track OFD, Undelivered, and Delivered status.
- Visual shipment progress timeline.
- View CPD dates and delivery attempts.
- Quick customer calling through phone links.

📷 Barcode Scanner

- Scan shipment barcodes using the device camera.
- Automatically identify the last 4 digits.
- Quick access to shipment details.

👨‍💼 Employee Management

- Search shipments by agent name.
- View employee-wise shipment records.
- Monitor employee shipment status.
- Track delivery attempts and performance.

📊 Performance Dashboard

- Live OFD overview.
- Undelivered shipment count.
- Delivered shipment count.
- Top 3 OFD pending agent alerts.
- Top 3 delivery performer highlights.

🔐 Admin Panel

- PIN-protected admin access.
- Add employee and shipment records.
- Search and manage shipment information.
- Import shipment data using CSV.
- Export records into CSV format.
- Manually trigger Google Sheets synchronization.

🔄 Google Sheets Integration

- Automatic shipment data synchronization.
- Refresh data every 60 seconds.
- Manual Force Sync option.
- Centralized data updates across connected devices.

📱 Progressive Web App (PWA)

- Mobile-friendly interface.
- Installable web application.
- Service Worker support.
- Offline access to previously saved data.
- Responsive layout for mobile and desktop.

🎨 Premium User Interface

- Modern glassmorphism design.
- Animated gradient background.
- Floating particle effects.
- Smooth transitions and interactive cards.
- Premium splash screen.
- Purple, electric blue, and cyan theme.

---

🛠️ Technology Stack

Technology| Purpose
HTML5| Application structure
CSS3| UI design and animations
JavaScript| Application functionality
Google Sheets| Shipment data source
LocalStorage| Local data storage
CSV| Data import/export
PWA| Installable application
Service Worker| Offline support
SHA-256| Admin PIN hash verification

---

📂 Project Structure

FLIP-BUDDY/
│
├── index.html       # Main application
├── icon.svg         # Application icon
├── manifest.json    # PWA configuration
├── sw.js            # Service Worker
│
└── README.md        # Project documentation

---

🚀 Getting Started

1. Clone Repository

git clone https://github.com/jankiavi01/Flip-Buddy.git

2. Open Project

cd Flip-Buddy

3. Run Application

Open "index.html" using a local development server or deploy the project using GitHub Pages.

For barcode scanning and PWA features, use HTTPS or localhost.

---

📖 How To Use

Employee Panel

1. Open FLIP-BUDDY.
2. Enter the last four digits of the Tracking ID.
3. Click Details to view shipment information.
4. Alternatively, scan the barcode or search by agent name.

Admin Panel

1. Open Admin Panel.
2. Enter the configured admin PIN.
3. Add or manage employee shipment records.
4. Import or export CSV files.
5. Synchronize shipment records with Google Sheets.

---

🔮 Future Development Roadmap

Planned improvements for future versions:

- [ ] Advanced delivery performance analytics.
- [ ] Real-time shipment status notifications.
- [ ] Advanced employee performance reports.
- [ ] Shipment filtering by pincode and hub.
- [ ] Role-based admin access.
- [ ] Secure cloud database integration.
- [ ] Detailed operational reports.
- [ ] Improved offline data synchronization.
- [ ] Enhanced dashboard and reporting tools.

---

🔒 Data & Security Notes

- Shipment data is synchronized from a published Google Sheets CSV source.
- LocalStorage keeps a device-specific copy of shipment records.
- Remarks are currently saved locally on the device.
- Admin PIN verification is currently client-side; production deployment should use server-side authentication and authorization.
- Do not upload real customer phone numbers or confidential shipment information to a public repository.

---

👨‍💻 Developer

Developed with ❤️ by Janki

GitHub: "@jankiavi01" (https://github.com/jankiavi01)

Project: "FLIP-BUDDY" (https://github.com/jankiavi01/Flip-Buddy)

---

<p align="center">
  <b>FLIP-BUDDY</b><br>
  Smarter Tracking. Better Performance. Faster Operations.
</p><p align="center">
  ⭐ If you like this project, consider giving it a star!
</p>
