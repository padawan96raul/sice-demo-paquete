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
4. Doble clic en `Crear acceso directo.cmd` (iconos «SICE servidor» y «SICE demo» en el Escritorio). Los iconos abren SICE en
   su propia ventana, sin consola, porque en algunas PC Windows no deja abrir un `.cmd` desde un acceso directo.
5. **Servidor:** abre «SICE servidor». La primera vez pregunta el dominio del correo y el usuario y nombre del jefe, y muestra
   una sola vez su contraseña temporal. Para que otras PC entren, el Firewall de Windows tiene que permitir el puerto 8480
   (lo autoriza Infraestructura; el comando está en `LEEME.txt`).

Más detalle en `LEEME.txt`, dentro de la carpeta.

## Huellas SHA-256

| Archivo | SHA-256 |
|---|---|
| `SICE-demo-parte-1-de-4.zip` | `9e084996f86407c11d317c67eca4e968841fb84b13edbabdd6f498619ee628fb` |
| `SICE-demo-parte-2-de-4.zip` | `734f1f93c33228e2c818bb71a21599b439fa628acfbe75501651556514b1a06c` |
| `SICE-demo-parte-3-de-4.zip` | `9ddd629aa5daa1629fc5ee18920a6472b71ba3d1e49359caedea2c20eab0c388` |
| `SICE-demo-parte-4-de-4.zip` | `3def865445013054e5cab47fe5f055f807ddf5a517f7e9b874290669777626a2` |
