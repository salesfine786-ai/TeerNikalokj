name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o *.zip -d game
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.13'
      - run: gradle assembleRelease bundleRelease
        working-directory: game
      - uses: actions/upload-artifact@v4
        with:
          name: TeerNikalo-APK
          path: game/app/build/outputs/apk/release/*.apk
      - uses: actions/upload-artifact@v4
        with:
          name: TeerNikalo-PlayStore-AAB
          path: game/app/build/outputs/bundle/release/*.aab
