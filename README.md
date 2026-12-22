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
| `SICE-demo-parte-1-de-4.zip` | `35fe45ded6b154cb08bb92c64c2df34ab5016f57359b9b6291fc889d1a2ed47e` |
| `SICE-demo-parte-2-de-4.zip` | `f2fa08450c149f76f639076694763b097fae6ecbe34bf66882829768c044d407` |
| `SICE-demo-parte-3-de-4.zip` | `57959ce4ebd82aece1bc56dad5c3164adf3836e997551e741a60017178bce92e` |
| `SICE-demo-parte-4-de-4.zip` | `c37fe32161f5758c0354faed7cd452c8285f1e7d252e176443f3a94a5a50581c` |
