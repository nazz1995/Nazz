name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: |
          unzip kaci-accent-gls-cordova.zip -d app
          cd app
          npm install -g cordova@12
          cordova platform add android@14
          cordova build android
      - uses: actions/upload-artifact@v4
        with:
          name: Kaci-Accent-GLS
          path: app/platforms/android/app/build/outputs/apk/debug/*.apk
