PC GAMES TV - PROYECTO INICIAL 0.1

IMPORTANTE
Este paquete contiene el CÓDIGO FUENTE del lanzador Android, no un APK ya compilado.
No ejecuta todavía archivos EXE de Windows. El motor de compatibilidad se desarrollará
y probará por separado; no se debe prometer compatibilidad hasta validarlo en el JVC.

OBJETIVO DEL PROYECTO
- Android TV / Android 14
- ABI objetivo: armeabi-v7a (la interfaz no contiene bibliotecas nativas)
- Interfaz horizontal en español
- Navegación por control remoto y ratón
- Dos entradas: Plants vs. Zombies e Ignition (1997)
- Permite seleccionar la carpeta de cada juego mediante el selector seguro de Android.

COMPILAR EN WINDOWS
1. Instalar Android Studio desde https://developer.android.com/studio
2. Instalar JDK 17 (Android Studio incluye una opción de JBR compatible).
3. Abrir Android Studio > Open y seleccionar esta carpeta PC_Games_TV_Proyecto.
4. Esperar la sincronización de Gradle.
5. Si Android Studio pide instalar Android SDK Platform 34, aceptar.
6. Menú Build > Build Bundle(s) / APK(s) > Build APK(s).
7. El APK se generará en app/build/outputs/apk/debug/app-debug.apk
8. Copiar ese APK a la carpeta APK de la memoria USB e instalarlo en el televisor.

CONFIGURACIÓN
- compileSdk 34
- targetSdk 28 para mantener compatibilidad amplia con el selector de carpetas.
- minSdk 23
- Plugin Android Gradle 8.4.2; requiere JDK 17.
- Proyecto Java sin dependencias externas.

SIGUIENTE FASE
Integrar un motor Windows que funcione realmente en ARMv7/Android 32 bits y probar primero
Plants vs. Zombies. La selección de carpetas solo guarda el acceso SAF; no ejecuta EXE.


COMPILACION EN LA NUBE (SIN ANDROID STUDIO)
Se incluye .github/workflows/android-build.yml para GitHub Actions.
1. Crear una cuenta gratuita en https://github.com/
2. Crear un repositorio nuevo y subir todos los archivos y carpetas de este proyecto.
3. Abrir la pestaña Actions del repositorio.
4. Seleccionar "Compilar PC Games TV" y pulsar "Run workflow".
5. Esperar a que termine la tarea.
6. Abrir la ejecución completada y descargar el artefacto "PC-Games-TV-APK".
7. Dentro del ZIP descargado estará app-debug.apk.
No se necesita instalar Android Studio en el PC. GitHub compila el proyecto en un servidor.
