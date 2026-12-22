# SICE · paquete para Windows

SICE (Sistema de Coordinación de Estatus) portátil: los cinco microservicios Java, el portal Angular, Java 21 (Eclipse Temurin)
y PostgreSQL 16. No hay que instalar nada. Se abre de dos formas, con datos separados:

| | Para qué |
|---|---|
| `SICE servidor.cmd` | Trabajar con el equipo. Corre en la PC del jefe de área y cada persona entra desde su navegador a `http://<PC del jefe>:8480/`. Sin datos de prueba; cuentas con contraseña propia de SICE (alta por el jefe con contraseña temporal, «Solicita tu cuenta», restablecer). |
| `SICE demo.cmd` | Mostrar el sistema. Solo en esa PC, con datos ficticios («(demo)», `@ejemplo.mx`), buzón simulado y directorio de prueba. |

Ninguna de las dos consulta TFS. En el servidor, el correo de estatus se descarga como `.eml` para enviarlo con Outlook.

## Cómo se usa

1. Baja los 4 ZIP (`SICE-demo-parte-1-de-4.zip` … `-4-de-4.zip`).
2. En cada uno: clic derecho → Propiedades → marca «Desbloquear» → Aceptar.
3. Descomprime los 4 en la misma carpeta, por ejemplo `C:\SICE-demo`. Juntos forman la carpeta `SICE-demo` completa.
4. Doble clic en `Crear acceso directo.cmd` (iconos «SICE servidor» y «SICE demo» en el Escritorio).
5. **Servidor:** abre «SICE servidor». La primera vez pregunta el dominio del correo y el usuario y nombre del jefe, y muestra
   una sola vez su contraseña temporal. Para que otras PC entren, el Firewall de Windows tiene que permitir el puerto 8480
   (lo autoriza Infraestructura; el comando está en `LEEME.txt`).

Más detalle en `LEEME.txt`, dentro de la carpeta.

## Huellas SHA-256

| Archivo | SHA-256 |
|---|---|
| `SICE-demo-parte-1-de-4.zip` | `40ddc06033250cfca99342aa0f3be983d8dc1eb49c5eb200922375315b20b1be` |
| `SICE-demo-parte-2-de-4.zip` | `cdaa77ae03a826a544abfe2f8b2f64f3d74f738cd7842fe67c28944d9db8b469` |
| `SICE-demo-parte-3-de-4.zip` | `adc562570e16017045e5bc0bcac6a0fc8a10698b828806c2e37f6ae492c17a4e` |
| `SICE-demo-parte-4-de-4.zip` | `7acd465706c25907414ec1c9351f0336cd6960f660e3ccc821c5e89d878cbb2f` |
