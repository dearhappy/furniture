# Virsa Heritage Woodworks — Production Deployment & Administrator Setup Guide

## 1. System Architecture Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend** | Standalone `index.html` (HTML5, Tailwind CSS, Vanilla JS, Chart.js) | Customer showroom, booking/custom/repair portals, and full Admin Panel. Deployable on Vercel, GitHub Pages, or Netlify with custom domain + HTTPS. |
| **Backend API** | Google Apps Script (`Code.gs`) | Server-side authentication (salted iterated SHA-256), session management, server-side Master ON/OFF enforcement, rate limiting, duplicate guard, and Drive uploads. |
| **Database** | Google Sheets (19 auto-initialized tabs) | Dynamic Row-1 header mapping (`buildHeaderIndexMap`) with `LockService` concurrency protection. |
| **Media Storage** | Google Drive (`VirsaFurniture_Media` folder) | Controlled image upload (JPG/PNG/WEBP, max 5 MB) with metadata tracked in `FileReferences`. |

---

## 2. Step-by-Step Backend Deployment (Google Apps Script + Sheets + Drive)

1. **Create Master Google Sheet**
   - Open [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet named **Virsa Heritage Woodworks — Master Database**.
2. **Open Apps Script Editor**
   - In the spreadsheet menu, click **Extensions → Apps Script**.
   - Delete any default `myFunction()` code and paste the entire contents of `Code.gs`.
   - Click **Save** (`Ctrl+S`).
3. **Initialize All 19 Database Tabs**
   - In the Apps Script toolbar, select `initializeDatabase` from the function dropdown and click **Run**.
   - Grant the requested Google Sheets and Google Drive permissions when prompted.
   - Verify that all 19 tabs (`AdminUsers`, `WebsiteSettings`, `Branding`, `Products`, `Categories`, `Bookings`, `CustomOrders`, `RepairRequests`, `Customers`, `Payments`, `Quotations`, `Offers`, `Testimonials`, `Enquiries`, `ActivityLogs`, `LoginHistory`, `FileReferences`, `Reports`, `SystemConfiguration`) are created with formatted Row-1 headers.
   - Confirm that `AdminUsers` stores only a random cryptographic salt and SHA-256 hash — never a plaintext password.
4. **Deploy as Web App**
   - Click **Deploy → New deployment**.
   - Click the gear icon next to *Select type* and choose **Web app**.
   - Set **Execute as**: `Me (your Google account)`.
   - Set **Who has access**: `Anyone` (required so public website visitors can browse products and submit enquiries; all admin endpoints remain strictly protected by server-side session token validation).
   - Click **Deploy** and copy the generated **Web App URL** (`https://script.google.com/macros/s/.../exec`).

---

## 3. Step-by-Step Frontend Deployment (Vercel / Static Hosting)

1. **Connect Backend URL (Two Options)**
   - **Option A (Recommended — Zero Code Edit):** Deploy `index.html` as-is, sign into `#/admin`, open **Master ON/OFF → Google Apps Script Backend Connection**, paste your Web App URL, and click **Save Backend URL**.
   - **Option B (Hardcoded for All Visitors):** Open `index.html`, locate `APP_CONFIG.API_URL = ''`, paste your Web App URL between the quotes, and save.
2. **Deploy to Vercel**
   - Create a folder containing `index.html` and `vercel.json`.
   - Upload via the [Vercel Dashboard](https://vercel.com) (drag-and-drop or GitHub repository import).
   - Add your custom domain (e.g., `www.yourfurniturebrand.in`) under **Project Settings → Domains**; Vercel provisions HTTPS automatically.

---

## 4. Initial Administrator Setup Instructions

1. Navigate to your website and click **Staff / Admin Portal** in the footer (or visit `https://yourdomain.com/#/admin`).
2. Sign in with the initial bootstrap credentials:
   - **Username:** `admin`
   - **Initial Password:** `123456`
3. **Mandatory First-Login Password Change:**
   - Upon first login, the backend locks all administrative modules and presents the **Mandatory Password Change** screen.
   - Enter `123456` as the current password and set a strong new password (minimum 8 characters).
   - Once updated, a fresh cryptographic salt and hash are saved in `AdminUsers`, and the full 12-module Admin Panel unlocks.
4. **Configure Your Business Identity:**
   - Open **Branding** to upload your workshop logo, set brand colours, and choose fonts.
   - Open **Website Content** to enter your exact showroom address, mobile number, WhatsApp number, business hours, and Google Maps link.
   - Open **Master ON/OFF** to enable or disable any of the 18 storefront modules at any time.

---

## 5. Optional External API Integrations

- **Automated WhatsApp Messaging:** Standard `wa.me` links (included out of the box) open pre-filled WhatsApp messages on the user's phone/desktop with zero API cost. If you later want automated server-sent WhatsApp status notifications, integrate the **Meta WhatsApp Business Cloud API** inside `Code.gs` (`UrlFetchApp.fetch`) using a Script Property token (`WHATSAPP_CLOUD_TOKEN`).
- **Online Payments:** The **Online Payment** Master Toggle enables advance-payment notices on booking confirmations. For automated checkout, add Razorpay Payment Links or Cashfree API calls via `Code.gs`.
- **Analytics:** Paste a Google Analytics 4 (`gtag.js`) snippet inside `<head>` of `index.html` if desired.
