# Plif para TV: actualizaciones

Repositorio aparte del de Plif para celular (`plifyt-updates`), para que nunca se mezclen.
Plif para TV (paquete `app.pliftv.android`) lee `version.json` al abrirse:

- `latest` / `latestName`: la versión más nueva (número interno y nombre que ve la gente).
- `minimum`: la versión más vieja que se puede seguir usando. Si la instalada es menor, obliga a actualizar.
- `apk`: dirección del APK; pasa por el servidor de estadísticas (`/tvapk/<versión>?u=1`), que cuenta la actualización aparte del celular.
- `sha256`: huella del APK, para comprobar que llegó entero.
- `notes`: texto que se muestra en el aviso.

Los APK están en `apk/` con el nombre `YTPlifTv-<versión>.apk`.
Descarga para la gente: https://plif-stats.plif-stats.workers.dev/tv
