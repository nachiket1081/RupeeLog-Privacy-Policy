# Privacy Policy for RupeeLog

**Last updated:** December 11, 2026

RupeeLog is an offline-first personal expense tracker designed to keep your financial data strictly on your device.

## 1. Information We Do Not Collect
RupeeLog does **not** require an account, sign-in, or internet connection to function. We do **not** collect, store on external servers, sell, or share:
- Your transactions, balances, categories, budgets, or merchant rules
- Your name, email address, phone number, or device identifiers
- Analytics, usage telemetry, crash logs, or advertising data

There are **no ads** and **no third-party analytics or tracking SDKs** in RupeeLog.

## 2. 100% On-Device Storage
All financial records—including expenses, income, categories, budgets, merchant rules, and capture logs—are stored locally on your device in an offline SQLite (Room) database and local app preferences.

## 3. Optional Permissions & Features
You can use RupeeLog completely manually without granting any special permissions. If you choose to enable optional automation features, all processing happens strictly on your device:

- **Notification Access (Optional):** When enabled by you in Android Settings, RupeeLog reads payment and bank notifications locally on your device to draft or log transactions. Phrases you mark as ignored and trusted merchant rules remain on your device.
- **Share-Sheet Screenshot OCR (Optional):** When you share a payment screenshot to RupeeLog, text recognition (via on-device Google ML Kit) runs locally on your device to extract transaction details. Images are not uploaded to any server.
- **Post Notifications (Optional):** Used only to alert you locally when a transaction is captured or needs your review.
- **Biometric / Device Lock (Optional):** Uses Android's `BiometricPrompt` locally to lock the app; RupeeLog never receives or stores your biometric data.
- **SMS Read Access (Sideload Test Build Only):** The Google Play edition of RupeeLog does **not** request or include `READ_SMS` permissions.

## 4. Backups, Imports & Data Deletion
- **CSV Statement Import & JSON Backup/Restore:** File access occurs only when you explicitly select a file using the Android system file picker. Backup files are saved wherever you choose.
- **Deleting Your Data:** You can delete individual transactions, clear processed capture logs, or remove all data at any time by clearing RupeeLog's app storage in Android Settings or uninstalling the app.

## 5. Changes to This Policy
If we update this Privacy Policy in a future release, the updated version will be reflected here and inside the app under **Settings & Data → Privacy & Security → Privacy Policy**.

## 6. Contact
If you have questions about this Privacy Policy, please contact the developer via the support email listed on the Google Play Store page.
