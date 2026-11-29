2.0.4: fix

- Update checks and one-time model downloads now work on PCs where antivirus web protection or a network filter sits in front of HTTPS ("CERTIFICATE_VERIFY_FAILED"). The app now also trusts the Windows certificate store, and falls back to Windows' own curl if needed.
