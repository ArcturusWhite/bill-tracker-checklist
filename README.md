# Bill Tracker – Checklist de Gastos

Aplicación mensual para registrar gastos, marcarlos como pagados, filtrarlos por categoría o tags y analizar el presupuesto de forma visual.

## Ejecutar localmente

Necesitas Node.js 20 o superior.

```bash
npm install
npm run dev
```

Abre la URL que muestra Vite (normalmente `http://localhost:5173`).

## Compilar para producción

```bash
npm run build
npm run preview
```

Los datos se guardan automáticamente en `localStorage`. La exportación genera un CSV compatible con Excel y respeta el mes y los filtros activos.

## Funciones

- Dashboard mensual con totales, progreso y checklist.
- Estados pagado, pendiente, vencido, programado y débito automático.
- Categorías con color e icono, tags personalizados y filtros combinables.
- Creación y edición de gastos, repetición y notas.
- Calendario mensual, análisis por categoría y resumen por tag.
- Diseño responsive con sidebar en escritorio y navegación inferior en móvil.
