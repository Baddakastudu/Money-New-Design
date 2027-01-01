# Money Desk (iPhone)

Shift Pay, leave, expenses, plan and exchanges in one offline app.

- Your data stays on your iPhone and in two files in iCloud Drive › Shortcuts:
  `Total.txt` (bank SMS) and `expense_data.json` (everything else).
- The app never sends data to the internet. GitHub only serves these five files;
  `sw.js` keeps a copy on the phone so the app opens offline.
- No personal data is stored in this repository.


## Offline screen lock

Open the updated app online once to refresh the offline cache. Open **⋯ More** at the top right and tap
**Set PIN** and enter the same six digits twice. Use **Lock now** to test it.
After setup, opening or reloading the app, switching apps or hiding the tab
requires unlocking. Switching to Shortcuts can also trigger the lock.
After five incorrect attempts, wait 30 seconds before trying again.

The lock works offline using Web Crypto. This browser stores a random salt
and PBKDF2-SHA256 verifier (600,000 iterations), separate from financial exports.
Set up the lock separately in each browser or installation with separate storage.

This screens the interface from casual viewing. It does not encrypt financial
records, backups or clipboard data. Anyone with access to browser storage
can bypass the lock. Keep a current backup before enabling it. There is no PIN
recovery. Clearing site data removes the lock and can erase unsaved records.
