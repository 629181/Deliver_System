# Delivery System

This project now includes:

- a **delivery partner Android app** in `:app`
- a separate **admin Android app** in `:admin`
- a shared **backend server** in `:backend`

## Current app flow

- Launches directly into the delivery partner app.
- Shows an assigned job with:
  - goods number
  - destination
  - admin instructions
  - checkpoint strings
  - status timeline
  - partner-to-admin message input
- Supports delivery status actions such as:
  - Item Taken
  - Dispatched
  - On the Way
  - Arrived at Checkpoint
  - Delivered
- The admin app can:
  - assign delivery jobs
  - set checkpoint strings
  - list registered partners (name + phone)
  - assign jobs to a selected partner phone number
  - select a job
  - send messages to the partner
- Checkpoints are **plain strings** only; there is no live tracking.

## Partner login flow

- Partner app requires authentication before showing delivery jobs.
- Partners can either **register** or **login** with:
  - name (registration)
  - phone number
  - password
- Backend supports multiple partners by unique phone number.
- Partners only see jobs assigned to their own phone number.
- Admin can fetch all registered partners from backend via `GET /partners`.

Seed partner for quick testing:

- phone: `9000000001`
- password: `pass1234`

## Shared backend

Both Android apps now use a configurable backend URL (saved per app) and expose **Save URL** + **Test backend** controls in the UI.

Run the backend with:

```powershell
cd "D:\My programmes\Delivery_System"
.\gradlew.bat :backend:run
```

Default URL is `http://10.0.2.2:8080` (Android emulator).
For real phones, set both apps to your computer LAN IP, for example:

- `http://192.168.1.10:8080`

## Firebase / production backend

Firebase repository implementations are still included for later integration.
When you are ready to connect Firebase, switch the repository provider to the Firebase implementations and add the Firebase configuration files for the project.

## Build

Verified in this workspace:

- Gradle: `9.3.1`
- Launcher JVM: `17.0.19`
- Daemon toolchain target: Java `21` (from `gradle/gradle-daemon-jvm.properties`)

```powershell
cd "D:\My programmes\Delivery_System"
.\gradlew.bat :app:assembleDebug :admin:assembleDebug
```

APK exports are copied to:

- `exports/apks/delivery-partner-debug.apk`
- `exports/apks/delivery-admin-debug.apk`

## Test

```powershell
cd "D:\My programmes\Delivery_System"
.\gradlew.bat :app:compileDebugKotlin :admin:compileDebugKotlin :backend:test
```
