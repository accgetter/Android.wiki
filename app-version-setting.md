edit build.gradle

```
android {
    compileSdkVersion project.androidTargetSdk
    buildToolsVersion project.androidBuildTools
    defaultConfig {
        minSdkVersion 9
        targetSdkVersion project.androidTargetSdk
        versionCode 341
        versionName '3.4.1'
    }
...
```