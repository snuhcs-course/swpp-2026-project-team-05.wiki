# Firebase Console observation — 2026-12-13 (KST)

Manual observations through the authenticated in-app browser; this record is not a provider export or a screenshot.

- DebugView: 18 events in the displayed 30-minute window: screen_view 7, analysis_view 4, article_open 3, comparison_open 1, search_result 1, search_submit 1, session_start 1. The timeline included article_open at 19:12:59, comparison_open at 19:13:08, search_submit at 19:15:18, and search_result at 19:15:19, matching the connected-device smoke.
- Performance, December 7–13, p90: analysis_display, 143 samples, 2.72 seconds; _app_start, 36 samples, 2.75 seconds. These are existing project observations. The chart comparison auto-selected version 27; these values do not isolate this version-26 smoke and are not a latency acceptance result.
- Crashlytics, December 7–13, open-issue and crash-event filters: no matching issues. This is not proof of forced-crash or ANR delivery. No production crash was induced.

Console pages (require team access): [DebugView](https://console.firebase.google.com/project/frameless-261e1/analytics/app/android:com.swpp.team5.frameless/debugview), [Performance](https://console.firebase.google.com/project/frameless-261e1/performance/app/android:com.swpp.team5.frameless/trends), [Crashlytics](https://console.firebase.google.com/project/frameless-261e1/crashlytics/app/android:com.swpp.team5.frameless/issues).
