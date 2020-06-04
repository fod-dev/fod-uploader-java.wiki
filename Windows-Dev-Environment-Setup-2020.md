# Java # 
1. Download and install latest JDK Java SE 8u*** version from this [link](https://www.oracle.com/java/technologies/javase-downloads.html). 
__Note__: Later versions didn't have internal JRE provided with the install. If you have time to research or know how to reference JRE from the more recent JDK please update this page with that information.
2. Create env variable _JAVA_HOME_ pointing to JDK full folder path.

# Building FoD Uploader
1. Build _FodUpload.jar_ file using `.\gradlew.bat`. Even though [ReadMe file](https://github.com/fod-dev/fod-uploader-java/blob/master/README.md) mentions to use `.\gradlew.bat -I init.gradle build`, it produced a smaller size file with missing references that caused an error when running the jar file. 
__Note__: Please update this, if you know the cause of that issue.
2. Jar file can be found in _build/libs_ folder. 
__Note__: I had to delete build folder in order to gen a new file. Please update this, if you know how to replace the old file.