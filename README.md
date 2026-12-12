# AniDownload Releases

Repositorio público oficial para la distribución de APKs firmados de **AniDownload** (Android Móvil + Android TV / Google TV) y su sistema automático de actualizaciones in-app.

- **Manifiesto de última versión:** [`latest.json`](https://raw.githubusercontent.com/bierkampr/anidownload-releases/main/latest.json)
- **Descargas:** Sección [Releases](https://github.com/bierkampr/anidownload-releases/releases)

La aplicación consulta automáticamente `latest.json` al iniciar, descarga el nuevo APK en segundo plano cuando `versionCode` supera al instalado, verifica su hash `SHA-256` y solicita al usuario confirmar la instalación.
