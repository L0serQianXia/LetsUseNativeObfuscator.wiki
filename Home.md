Welcome to the LetsUseNativeObfuscator wiki!

# The Project
This is a tool to help you compiler the source that created by NativeObfuscator(https://github.com/radioegor146/native-obfuscator)  
!!!**you should install MinGW first**!!!

# How to use
1. `java -jar native-obfuscator.jar <jarfile> <dir>` to create the cpp sources of your jar file  
2. copy `LetUsUseNativeObfuscator.jar, jni.h, jni_md.h, jvmti.h` to `<dir>\cpp\`  
3. open cmd.exe and run `cd <dir>\cpp`  
4. run `java -jar LetUsUseNativeObfuscator.jar` and it will create DLL "My32Shit.dll" & "My64Shit.dll" (Sorry for the file name. I will change it in the future)  
