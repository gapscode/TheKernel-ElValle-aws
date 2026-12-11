# El Valle POS en AWS

Punto de venta para Silpanchería El Valle, desplegado con **Amazon S3 y CloudFront** como proyecto práctico de la ruta **AWS Certified Cloud Practitioner (CLF-C02)**.

**Demo en AWS:** [enlace de CloudFront]

> El Valle POS es un **proyecto grupal** ([repositorio original](https://github.com/almandro/TheKernel-ElValle)), ya desplegado en Vercel. Este fork documenta un despliegue alternativo de su frontend en AWS.
> **Despliegue en AWS:** Gabriel Jhoan Cespedes Garcia.

## Funciones

- Punto de venta táctil.
- Comandas para cocina y barra.
- Administración de inventario, costos, compras, proveedores y ventas.

**Tecnologías:** React, TypeScript, Vite y Tailwind CSS.

## Arquitectura en AWS

```mermaid
flowchart LR
    U[Usuario] -->|HTTPS| CF[Amazon CloudFront]
    CF -->|Acceso privado OAC| S3[(Amazon S3, us-east-1)]
```

| Servicio | Función |
|---|---|
| Amazon S3 | Almacena los archivos compilados |
| Amazon CloudFront | Entrega la web por HTTPS sin hacer público el bucket |

## Cómo desplegarlo

1. Compilar (Node.js 22.12 o posterior): `npm ci && npm run build`.
2. Crear un bucket S3 con **Block all public access** activado.
3. Subir el contenido de `dist/`.
4. Crear una distribución de CloudFront con acceso privado al bucket.
5. Configurar `index.html` como **Default root object**.

## Seguridad y costos

- Bucket privado y cifrado con SSE-S3.
- No se publican claves ni archivos `.env`.
- La administración no pide inicio de sesión: usar solo datos de demostración.
- Diseñado para un uso mínimo, dentro de la capa gratuita o los créditos.

## Limitaciones de la versión en AWS

No incluye backend, por lo que la sincronización entre dispositivos y el Copiloto IA no funcionan. Cada navegador guarda sus datos. Una mejora posible es usar API Gateway, Lambda y DynamoDB.

## Evidencias

| Evidencia | Imagen |
|---|---|
| Web funcionando | ![Web](docs/aws/capturas/01-web.png) |
| Archivos en S3 | ![Bucket](docs/aws/capturas/02-bucket.png) |
| Acceso público bloqueado | ![Bloqueo](docs/aws/capturas/03-bloqueo.png) |
| Distribución de CloudFront | ![CloudFront](docs/aws/capturas/04-cloudfront.png) |
| Acceso directo a S3 denegado | ![Denegado](docs/aws/capturas/05-denegado.png) |

## Desarrollo local

```bash
npm install
cp .env.example .env
npm run dev
```

La aplicación queda en `http://localhost:3000`.

## Limpieza de recursos en AWS

1. Deshabilitar la distribución de CloudFront, esperar y eliminarla.
2. Vaciar y eliminar el bucket de S3.
