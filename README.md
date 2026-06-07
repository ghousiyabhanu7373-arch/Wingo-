.github/workflows/build.yml
name: Build WinGo APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Extract project from tar.gz
        run: |
          tar -xzf "wingo-autobet-android (1).t"* || tar -xzf wingo-autobet-android*.tar.gz || tar -xzf *.tar.gz
          ls -la

      - name: Find project root (has build.gradle)
        run: |
          PROJECT_DIR=$(find . -name "build.gradle" -not -path "*/app/*" | head -1 | xargs dirname)
          echo "Found project at: $PROJECT_DIR"
          echo "PROJECT_DIR=$PROJECT_DIR" >> $GITHUB_ENV

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.4"

      - name: Build Debug APK
        working-directory: ${{ env.PROJECT_DIR }}
        run: gradle assembleDebug --stacktrace

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: WinGoAutoBet-APK
          path: "**/app/build/outputs/apk/debug/app-debug.apk"
          retention-days: 30
