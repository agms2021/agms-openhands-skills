---
name: agms-android-profiler
description: Diagnose Android startup latency, UI jank, ANRs, CPU and memory pressure, battery use, and Perfetto traces for AGMS Android apps.
---
# AGMS Android Profiler
1. Record symptom, app/build, device/Android version, reproduction and repeatability.
2. Capture baseline timings, Logcat, traces, memory and battery observations.
3. Choose narrow measurement: Perfetto for scheduling/frame stalls; Android Studio Profiler for CPU/memory/energy; Logcat and ANR traces for crashes/freezes.
4. State a falsifiable root-cause hypothesis and confirming/refuting evidence.
5. Change only the responsible code path; avoid speculative rewrites.
6. Repeat the same test and compare measurements.
7. Run relevant unit, instrumentation and compile checks; mark device-only behavior unverified unless device-tested.
8. Do not build a release APK for every small fix. Preserve offline-first behavior, architecture, authentication and security decisions unless authorized.
Output: symptom, environment, baseline, evidence, root cause, minimal fix, validation, residual risks and whether APK/device test is necessary.
This AGMS-authored companion is not a Google-authored skill or endorsement. References: https://developer.android.com/topic/performance and https://perfetto.dev/docs/.