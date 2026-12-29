# SICE · paquete para Windows

SICE (Sistema de Coordinación de Estatus) portátil: los cinco microservicios Java, el portal Angular, Java 21 (Eclipse Temurin)
y PostgreSQL 16. No hay que instalar nada. Se abre de dos formas, con datos separados:

| | Para qué |
|---|---|
| `SICE servidor.cmd` | Trabajar con el equipo. Corre en la PC del jefe de área y cada persona entra desde su navegador a `http://<PC del jefe>:8480/`. Sin datos de prueba; cuentas con contraseña propia de SICE (alta por el jefe con contraseña temporal, «Solicita tu cuenta», restablecer). |
| `SICE demo.cmd` | Mostrar el sistema. Solo en esa PC, con datos ficticios («(demo)», `@ejemplo.mx`), buzón simulado y directorio de prueba. |
| `Cargar datos de la 4.13.cmd` | Pasar a SICE servidor los proyectos, cuentas e historial de una PC que usaba la versión 4.13: con SICE cerrado, arrastra su `estatus.db` (con la carpeta `adjuntos` al lado) sobre este archivo. Simula, muestra un reporte y solo carga si confirmas; antes guarda un respaldo. |

TFS y el correo se usan con la cuenta del Instituto de cada persona: cada quien la captura en SICE, «Mi conexión» (se guarda
cifrada con una llave que solo existe en la PC del jefe y nunca se muestra). Cuando la contraseña cambia en el Instituto y TFS o el
correo la rechazan, SICE avisa y la vuelve a pedir. En el servidor, TFS se enciende con `tfs.hosts` en `sice-servidor.properties`;
sin eso, los hallazgos se cargan con archivo o pegando la tabla y el correo se descarga como `.eml`. La demo no toca sistemas reales:
trae un TFS y un buzón simulados que piden la cuenta igual (la contraseña es la clave de la sesión).

## Cómo se usa

1. Baja los 4 ZIP (`SICE-demo-parte-1-de-4.zip` … `-4-de-4.zip`).
2. En cada uno: clic derecho → Propiedades → marca «Desbloquear» → Aceptar.
3. Descomprime los 4 en la misma carpeta, por ejemplo `C:\SICE-demo`. Juntos forman la carpeta `SICE-demo` completa.
4. Doble clic en `Crear acceso directo.cmd` (iconos «SICE servidor» y «SICE demo» en el Escritorio). Los iconos abren SICE en
   su propia ventana, sin consola, porque en algunas PC Windows no deja abrir un `.cmd` desde un acceso directo.
5. **Servidor:** abre «SICE servidor». La primera vez pregunta el dominio del correo y el usuario y nombre del jefe, y muestra
   una sola vez su contraseña temporal. Para que otras PC entren, el Firewall de Windows tiene que permitir el puerto 8480
   (lo autoriza Infraestructura; el comando está en `LEEME.txt`).

Más detalle en `LEEME.txt`, dentro de la carpeta.

## Huellas SHA-256

| Archivo | SHA-256 |
|---|---|
| `SICE-demo-parte-1-de-4.zip` | `942c6cc91538e84e6b7a3aa9cb4a220aadc63d0abe88ab3813131eb5ed6fd54e` |
| `SICE-demo-parte-2-de-4.zip` | `244a2ee7c2ae6ff6e7c58a681673f32a317bac656ed83defd60dc4bad5eff13d` |
| `SICE-demo-parte-3-de-4.zip` | `c351ad34ae737f8cb2800b6718d79a0f4c422f8ba2f0e4c9f7ff0260845eb5b7` |
| `SICE-demo-parte-4-de-4.zip` | `bc5dfe79a79423ad5a763e48da44fae64da4aac93c779b4d2b5bf4543ff73961` |
