# Remaining Issues and Verification Limits

- The app uses demo routes, simulated dispatcher updates and simulated payments. It is not a live taxi dispatch or payment service.
- The recorded demonstration does not show the Firebase Console edits themselves or explicitly confirm that the second account's history is empty.
- Rejected cancellation, NO_DRIVERS, offline retry and duplicate-ID reconciliation, offline receipt reopening, password reset, large-text persistence, keyboard visibility and all Back-navigation cases were not fully verified in the available evidence. They are not claimed as passed.
- The Android emulator exhibited slow performance and occasional System UI/installation errors when screen recording on the development PC. The app was relaunched and the main demo was completed afterward.
- The Account screen crash encountered during development was corrected, and sign-out/account registration was demonstrated after the fix.
- Firebase client settings are project-specific; the evaluator must use their own configuration or the course-approved arrangement. No account passwords or private keys are included in the source archive.
