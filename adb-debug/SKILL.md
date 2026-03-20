---
name: adb-debug-skill
description: Confirm Android device state via adb when static context is insufficient. Use to retrieve live facts like app/UI state, system properties, network, battery, and advanced power management (Doze, sleep, wakelocks, alarms).
---

# ADB Debug Skill

## Overview

Use `adb` to verify facts on the user's Android device instead of guessing from indirect evidence. Keep data collection narrowly scoped to the current question and report exact observations.

## Connection Workflow

1. Run `adb devices` first.
2. If no device appears, or the device is `offline` or otherwise unreachable, run `stop_remote_adb`, then `start_remote_adb`, then rerun `adb devices`.
3. If multiple devices are listed, target the intended device with `adb -s <serial> ...`.
4. If the device is still unavailable, report the exact adb state and stop rather than guessing.

## Collection Rules

- Prefer the smallest command set that answers the question.
- Capture raw values before summarizing them.
- Distinguish direct observation from inference.
- Avoid changing device state unless the user asked for it or the diagnosis requires it.
- Avoid long-running log collection unless it is necessary for the task.

## Common Checks

### Package and App State

- Find a package: `adb shell pm list packages | rg -i '<keyword>'`
- Read package details: `adb shell dumpsys package <package>`
- Read version info: `adb shell dumpsys package <package> | rg 'versionName|versionCode'`
- Check whether a process is alive: `adb shell ps -A | rg '<package>|<process>'`
- Inspect permissions or app ops when relevant: `adb shell appops get <package>`

### Foreground Screen and Activity

- Read the resumed activity: `adb shell dumpsys activity activities | rg 'mResumedActivity|topResumedActivity'`
- Read the focused window: `adb shell dumpsys window windows | rg 'mCurrentFocus|mFocusedApp'`
- Inspect the current tasks if navigation matters: `adb shell dumpsys activity recents`

### Device and System State

- Read a property: `adb shell getprop <key>`
- List matching properties: `adb shell getprop | rg '<keyword>'`
- Read a setting: `adb shell settings get system <key>`
- Read secure or global settings when needed: `adb shell settings get secure <key>`, `adb shell settings get global <key>`
- Read battery state: `adb shell dumpsys battery`
- Read storage summary: `adb shell df -h`
- Read display details: `adb shell wm size`, `adb shell wm density`
- Read network details: `adb shell ip addr`, `adb shell dumpsys wifi`, `adb shell dumpsys connectivity`

### Power and Sleep State

- Check Doze (Device Idle) status and history: `adb shell dumpsys deviceidle`
- Check comprehensive battery and wake history: `adb shell dumpsys batterystats`
- Read wakefulness and current wake locks: `adb shell dumpsys power`
- Inspect recent wakeups and pending alarms: `adb shell dumpsys alarm`
- Track framework Doze state transitions: `adb logcat -b events | rg 'device_idle'`
- Check kernel-level deep suspend transitions: `adb shell dmesg | rg -i 'PM: suspend'`
- Export full bugreport for offline Battery Historian analysis: `adb bugreport bugreport.zip`

### Logs and Crash Evidence

- Dump recent logs: `adb logcat -d`
- Filter logs for a package or keyword: `adb logcat -d | rg -i '<package>|crash|fatal|anr|exception>'`
- Read activity manager state around crashes or ANRs: `adb shell dumpsys activity`
- Read dropbox entries when crash traces are needed: `adb shell dumpsys dropbox --print`

### UI Evidence

- Capture a screenshot: `adb exec-out screencap -p > /tmp/android-screen.png`
- Dump UI hierarchy: `adb shell uiautomator dump /sdcard/window_dump.xml`
- Pull the UI dump locally: `adb pull /sdcard/window_dump.xml /tmp/window_dump.xml`

## Reporting Back

- State the commands that were run if they matter to the conclusion.
- Quote the key observed values, then give the answer in plain language.
- Mention the device serial when multiple devices are present or device identity matters.
- State the failure mode explicitly when blocked: no device, unauthorized, offline, unsupported shell command, or missing package.

## Example Requests

- Confirm whether the user's device has package `com.example.app` installed and which version is present.
- Check which activity is currently in the foreground on the connected Android device.
- Verify whether a device setting is enabled instead of inferring it from app behavior.
- Pull a screenshot or UI hierarchy when the answer depends on what is actually on screen.
