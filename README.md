<p align="center">
  <img src=".github/banner.svg" alt="Kardex · Web: Panel web del sistema de ventas e inventario Kardex" width="100%">
</p>

# Kardex · Web

## Qué es

Panel web del **sistema de ventas e inventario Kardex**. Consume la API de
[`kardex.com_backend`](https://github.com/jomaguevco/kardex.com_backend) y está desplegado en
**[kardex-com.vercel.app](https://kardex-com.vercel.app)**.

## Módulos

| Módulo | Qué hace |
|---|---|
| Dashboard | Indicadores y gráficos de ventas e inventario |
| Ventas, compras y pedidos | Registro y seguimiento de operaciones |
| Productos y kardex | Catálogo, movimientos y ajustes de inventario |
| Clientes y proveedores | Gestión de terceros |
| Reportes | Exportación a PDF y Excel |
| Portal de clientes y webchat | Acceso del cliente a sus pedidos y chat de atención |
| Códigos de barras | Lectura con la cámara para agilizar ventas |

## Stack

- **Next.js 14** (App Router) + **React 18** + **TypeScript**
- **Tailwind CSS** para estilos
- **TanStack Query** para datos remotos, **React Hook Form** para formularios
- **Recharts** para gráficos, **jsPDF** para reportes

## Cómo ejecutarlo

```bash
npm install
cp env.local.example .env.local   # configurar la URL de la API
npm run dev                        # http://localhost:3000
```

Otros comandos: `npm run build`, `npm run start`, `npm run type-check`.

## Repositorios relacionados

- [`kardex.com_backend`](https://github.com/jomaguevco/kardex.com_backend): API REST
- [`chatdex`](https://github.com/jomaguevco/chatdex): chatbot de WhatsApp con voz que registra pedidos en Kardex

---

<p align="center">
  <sub>Hecho por <a href="https://github.com/jomaguevco">José Mariano Guevara</a> · Chiclayo, Perú</sub>
</p>
