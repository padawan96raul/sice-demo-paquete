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
| `SICE-demo-parte-1-de-4.zip` | `11eeef37bd8d95dbb97efc61f5e25b629243e369dc488fc5edbf33280e473c8f` |
| `SICE-demo-parte-2-de-4.zip` | `e2a2ac60b576fa6cdad1d46e73193754cbfa1e84b9a3f1fdd280e463c0247d6d` |
| `SICE-demo-parte-3-de-4.zip` | `8ea10e8c7e06c372f0df699be4da7a6cd92ea147cd488edb28139e3c3d11cad8` |
| `SICE-demo-parte-4-de-4.zip` | `6e41f9b63f09bb31745c84206553e5ed3c6fed64f889b73b6ef23ffa105b5bbd` |
