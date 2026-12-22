# SICE · demostración para Windows

Paquete de demostración de SICE (Sistema de Coordinación de Estatus): los cinco microservicios Java, el portal Angular,
Java 21 (Eclipse Temurin) y PostgreSQL 16 portátiles. Todos los datos son ficticios («(demo)», `@ejemplo.mx`). No envía
correos reales ni consulta TFS ni el Directorio Activo: usa un buzón simulado y un directorio de prueba.

## Cómo se usa

1. Baja los 4 ZIP (`SICE-demo-parte-1-de-4.zip` … `-4-de-4.zip`).
2. En cada uno: clic derecho → Propiedades → marca «Desbloquear» → Aceptar.
3. Descomprime los 4 en la misma carpeta, por ejemplo `C:\SICE-demo`. Juntos forman la carpeta `SICE-demo` completa.
4. Abre `SICE demo.cmd`. La ventana negra muestra los usuarios y la clave de esa sesión; el navegador abre
   `http://127.0.0.1:8480/`. Todo escucha solo en esa PC.

Más detalle en `LEEME.txt`, dentro de la carpeta.

## Huellas SHA-256

| Archivo | SHA-256 |
|---|---|
| `SICE-demo-parte-1-de-4.zip` | `a4cdc57453a69777b3d3dbc092a6a7bb88fd82a383ae8defe2468a92af9ea47c` |
| `SICE-demo-parte-2-de-4.zip` | `420997fd10baf035c5291ae9445e5c284742066324a4d7bed9847c3442028220` |
| `SICE-demo-parte-3-de-4.zip` | `5101c66b138baec2182c66ce3eb8d3018a87851685923259f8118e4ed0f722c0` |
| `SICE-demo-parte-4-de-4.zip` | `4de66f92e188927b7afaafd614ebf22fbe95fa8e7b03ae6dd9afcf7e95f60cbc` |
