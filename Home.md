## Configuarción de internet en AndroidManifest.xml
```
    <uses-permission android:name="android.permission.INTERNET"/>

```
## Exclusión de licencias de permisos en el archivo build.gradle de nivel de módulo
```
  packagingOptions {
        exclude 'META-INF/ASL2.0'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/license.txt'
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/notice.txt'
    }
```
## Incorporación de bibliotecas de REST
```
     implementation 'org.springframework.android:spring-android-rest-template:2.0.0.M3'
    implementation 'com.fasterxml.jackson.core:jackson-databind:2.3.2'
```