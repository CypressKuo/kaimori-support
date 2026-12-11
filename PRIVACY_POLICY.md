# Kaimori — Privacy Policy

**English** | [繁體中文](./PRIVACY_POLICY.zh-TW.md) | [日本語](./PRIVACY_POLICY.ja.md) | [한국어](./PRIVACY_POLICY.ko.md) | [Español](./PRIVACY_POLICY.es.md) | [Português (Brasil)](./PRIVACY_POLICY.pt-BR.md) | [Deutsch](./PRIVACY_POLICY.de.md) | [Français](./PRIVACY_POLICY.fr.md)

**Last Updated:** 2026-12-08

---

## Your Data Belongs Only to You

**Kaimori** is built with a **Local-First** architecture. We respect your privacy and design our app around data minimization, zero tracking, and zero ads.

### 1. Local-Only Mode (Signed Out)
- If you do not sign in, all categories, product names, brands, photos, ratings, notes, price history records, and shopping list items (including source notes and reference links) you create in Kaimori remain **exclusively on your device** and are never transmitted to external servers.

### 2. Optional Sign-In & Cloud Sync (Kaimori Pro)
- **Account Information (Data Minimization):** If you choose to sign in with Apple or Google, we store only your User ID and optional email address (Apple "Hide My Email" supported) in Google Firebase. We **do not** collect or store your real name in our database.
- **Cross-Device Cloud Sync:** When you sign in and subscribe to **Kaimori Pro**, your categories, product records, price history, shopping list items (including source notes and reference URLs), and compressed thumbnails are synced over encrypted connections to your isolated Google Firebase (Cloud Firestore & Cloud Storage) workspace solely for your own cross-device access and backup.
- **Subscription Verification:** When purchasing or restoring a subscription, store transaction receipts are verified server-side to confirm your Kaimori Pro entitlement and monthly AI credit allowance.

### 3. Optional AI Smart Entry & Share Import (Packages, Receipts, Links & Screenshots)
- **On-Device Pre-Screening & Metadata Extraction:** When you explicitly tap an AI scan or Share Import action, images are screened offline on your device first for clarity and receipt features. For shared product links, public webpage title/description metadata is fetched directly from your device (without server-side scraping).
- **Cloud Recognition Without Model Training:** Only after you explicitly trigger AI recognition and pass pre-screening are the compressed image and/or shared text, webpage title/description, and reference URL transmitted securely to Google Cloud Vertex AI (Gemini) to extract product name, brand, category, price, source note, or receipt line items. **Your images and shared content are used solely to return recognition results and are never used to train AI models.**
- **AI Credit Ledger & Anti-Abuse Records:** To maintain accurate AI credit balances and prevent abuse, the server maintains an owner-read-only credit ledger under your account (deleted when you delete your account) and retains de-identified system logs (containing no product details, photos, or personal information) for a limited period (30 days). To prevent repeated free-trial abuse, a non-reversible cryptographic hash (containing no recoverable personal data) is recorded when the one-time free trial is claimed.

### 4. No Tracking, No Ad SDKs, No Data Selling
- Kaimori **does not track** you across apps or websites (Tracking = No) and **does not include** any third-party advertising SDKs or behavioral tracking frameworks.
- We never sell or rent your personal data or shopping records to third parties.

### 5. Device Permissions
- **Camera & Photo Library (Optional):** Used solely when you take or select product thumbnails or initiate AI package/receipt scanning.
- **Local Notifications (Optional):** Used solely when you enable the "Pending Review 3-Day Reminder" setting, scheduled locally without any external push server.
- **File Export & Import (Optional):** When exporting or importing JSON backups, files are handled directly through the system Files interface under your control.

### 6. Account & Data Deletion
- You can permanently delete your account and all cloud-stored categories, products, price records, shopping list items, credit ledger entries, and photos at any time inside the app via **Menu & Settings → Account Management → Delete Account & Cloud Data**, and choose whether to keep or erase your local device records.

### 7. Contact Us
If you have any questions regarding this Privacy Policy, please reach out via [Kaimori Support Issues](https://github.com/CypressKuo/kaimori-support/issues).
