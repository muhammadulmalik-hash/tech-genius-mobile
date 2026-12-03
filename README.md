# Tech Genius mobile apps (Android)

Two separate installable Android apps that wrap the live websites.
No Play Store upload — these are APK files for direct install on a
phone (sideload).

| App | App ID | Live site | Project |
|-----|--------|-----------|---------|
| Tech Genius CBT | `com.techgenius.cbt` | https://tech-genius-cbt.vercel.app | `cbt-app/` |
| Tech Genius JAMB Practice | `com.techgenius.jambpractice` | https://tech-genius-jamb-practice.vercel.app | `jamb-app/` |

Each app loads its live site (Capacitor `server.url`), so site updates
appear in the app immediately with no new build. Paystack checkout
(`*.paystack.com`) is allowed to navigate inside the app, so payments
work without leaving it.

## How the APKs are built

The APKs are built by GitHub Actions (`.github/workflows/build-apks.yml`)
on every push to `main`, or on demand from the Actions tab. The build
runs `npm ci`, then `./gradlew assembleRelease` for each app, and uploads
the two signed release APKs as artifacts (`tech-genius-cbt-release` and
`tech-genius-jamb-practice-release`).

Signing: the release keystores and their passwords live ONLY in this
repo's GitHub Actions secrets (never committed):
`CBT_KEYSTORE_BASE64`, `CBT_KEYSTORE_PASSWORD`, `CBT_KEY_ALIAS`,
`CBT_KEY_PASSWORD`, `JAMB_KEYSTORE_BASE64`, `JAMB_KEYSTORE_PASSWORD`,
`JAMB_KEY_ALIAS`, `JAMB_KEY_PASSWORD`.

## Why GitHub Actions

The developer's VM blocks Java's network access, so Gradle cannot
download the Android Gradle Plugin there. The cloud runners have full
internet access, so the build runs here instead.

## Local build (if Java networking works)

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export ANDROID_HOME=$HOME/Android/sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export GRADLE_USER_HOME=$HOME/.gradle
export JAVA_OPTS="-Djava.net.preferIPv4Stack=true"
export PATH=$HOME/gradle/gradle-9.8.2/bin:$PATH

cd cbt-app/android && gradle assembleRelease --no-daemon --console=plain
cd ../../jamb-app/android && gradle assembleRelease --no-daemon --console=plain
```

Outputs (signed release APKs):
- `cbt-app/android/app/build/outputs/apk/release/app-release.apk`
- `jamb-app/android/app/build/outputs/apk/release/app-release.apk`

## Keystores — KEEP SAFE

The release keystores and their passwords are NOT in this repo. They
live in GitHub Actions secrets and in a safe local copy. Without the
keystore + passwords, an update to the same app can never be signed —
Android refuses an update signed with a different key.
