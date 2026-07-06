# Bill Tracker – Checklist de Gastos

Aplicación para registrar gastos, marcarlos como pagados, filtrarlos por categoría o tags y analizar el presupuesto por día, semana, mes o rango personalizado.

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

- Dashboard por rango de fechas con totales, progreso y checklist.
- Montos decimales conservados y mostrados siempre con dos decimales.
- Administración persistente de categorías: nombre, color, ícono y reasignación al eliminar.
- Estados pagado, pendiente, vencido, programado y débito automático.
- Categorías con color e icono, tags personalizados y filtros combinables.
- Creación y edición de gastos, repetición y notas.
- Eliminación segura de gastos con confirmación y actualización inmediata de los resúmenes.
- Análisis por categoría y resumen por tag para el período seleccionado.
- Diseño responsive con sidebar en escritorio y navegación inferior en móvil.
