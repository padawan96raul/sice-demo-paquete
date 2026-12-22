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
| `SICE-demo-parte-1-de-4.zip` | `3c1618151920cc7a1f47f89909b0e18d0ca5fe56ff12ca2ee4d06c4f67d854ee` |
| `SICE-demo-parte-2-de-4.zip` | `d28a5bc422e8ee0c12d131916e0b25adc05f14a12721446b435e5a4c92f10a79` |
| `SICE-demo-parte-3-de-4.zip` | `7326821c9080182d64c9bd2c3565e202ca3e515c26fd0aa011dd7fba47194f2e` |
| `SICE-demo-parte-4-de-4.zip` | `a64ff5b11a9e1495c288de9f6a89ade4dfbfbf0ccb79d3a40a531fa7a84b4a4b` |
