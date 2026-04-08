## What you need before starting

| Requirement        | Version                                      |
|--------------------|----------------------------------------------|
| Android Studio     | Hedgehog (2023.1.1) or newer                |
| JDK                | 17 (comes bundled with Android Studio)      |
| Android API level  | 26 (Android 8.0 Oreo) or higher             |
| Firebase account   | With Firestore and Storage enabled          |

---

## Step 1: Clone the repository

```bash
git clone https://github.com/CMPUT301W26rocket/rocket-events.git
```

Open Android Studio, choose **File → Open**, and select the cloned folder.  
Wait for Gradle to sync — this may take a few minutes on first run.

---

## Step 2: Add Firebase credentials

The app connects to Firebase Firestore and Storage. You need a `google-services.json` file from the Firebase console:

1. Go to https://console.firebase.google.com  
2. Open the project → **Project Settings → Your apps**  
3. Download `google-services.json`  
4. Place it in the `app/` directory (same level as `app/build.gradle`)  

Without this file the app will not compile.

---

## Step 3: Deploy Firestore indexes

Some queries (event history, notification sorting) require composite Firestore indexes. Deploy them once before running:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only firestore:indexes --project eventlotteryapp-24fc3
```

If you skip this step, those screens will silently show empty lists.

---

## Step 4: Run the app

1. Connect a physical Android device (API 26+) via USB, or create an emulator in Device Manager with API 26 or higher  
2. Select your device from the device dropdown in Android Studio  
3. Click **Run ▶** or press `Shift + F10`  

The app will install and launch automatically. On first launch you will be taken to the profile setup screen — enter your name and email to get started.

---

## Running the tests

### Unit tests (JUnit — no device required)

Right-click `app/src/test/java` in the Project panel → **Run 'Tests in com.example...'**

Or from the terminal:

```bash
./gradlew test
```

---

### Instrumented UI tests (Espresso — requires a connected device or running emulator)

Right-click `app/src/androidTest/java` in the Project panel → **Run 'Tests in com.example...'**

Or from the terminal:

```bash
./gradlew connectedAndroidTest
```

The full suite is **421 UI tests + 97 unit tests**. Allow **15–20 minutes** for the full instrumented run.

---

## Troubleshooting

| Problem                               | Fix                                                                 |
|--------------------------------------|----------------------------------------------------------------------|
| Gradle sync fails                    | File → Invalidate Caches → Restart                                   |
| google-services.json error           | Make sure the file is in `app/`, not the project root                |
| Empty event history / notifications  | Deploy Firestore indexes (Step 3)                                    |
| Tests won't start                    | Make sure an emulator is running before launching instrumented tests |

---