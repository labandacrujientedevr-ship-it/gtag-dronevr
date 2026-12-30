Drones VR: Ciudad — compilación APK en la nube

No necesitas instalar Android Studio ni Gradle en tu PC.

1. Entra en https://github.com/ y crea una cuenta o inicia sesión.
2. Crea un repositorio nuevo. Puedes llamarlo DronesVR.
3. En el repositorio, selecciona Add file > Upload files.
4. Descomprime este proyecto en tu PC y sube todos sus archivos y carpetas,
   incluida la carpeta oculta .github/workflows/build-apk.yml.
5. Pulsa Commit changes.
6. Abre la pestaña Actions y selecciona "Crear APK Android".
7. Si aparece, pulsa Run workflow y espera a que termine en verde.
8. En el resultado del proceso, descarga el artefacto "DronesVR-APK".
   Dentro encontrarás app-debug.apk.

El proyecto usa tu HTML original como app/src/main/assets/index.html.

Notas:
- La compilación necesita Internet porque el juego carga Three.js desde jsDelivr.
- Android WebView no ofrece WebXR de forma estándar; el modo VR puede no funcionar.
- Los controles originales están orientados a teclado. En móvil se necesita adaptar
  la interfaz para controles táctiles.
- La APK de depuración sirve para pruebas e instalación manual, no es una publicación
  firmada para Google Play.
