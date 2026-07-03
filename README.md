# MPlayer - Android APK

多媒體文件瀏覽與播放器（H5 版）

## 方法一：使用 Android Studio（推薦）

1. 下載安裝 Android Studio：
   https://developer.android.com/studio

2. 打開此資料夾：
   File → Open → 選擇 MPlayer-Android 資料夾

3. Android Studio 會自動下載 Gradle wrapper 和所需組件

4. 構建 APK：
   Build → Build Bundle(s) / APK(s) → Build APK

5. APK 生成位置：
   app/build/outputs/apk/debug/app-debug.apk

## 方法二：使用線上 APK 生成器（最快）

1. 打開此網址：https://pwabuilder.com
2. 上傳 index.html 檔案
3. 點擊 Generate APK
4. 下載 APK

## 方法三：手動構建

如果已安裝 Android SDK：

1. 生成 Gradle wrapper：
   gradle wrapper

2. 構建 debug APK：
   ./gradlew assembleDebug

3. APK 路徑同上
