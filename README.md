# Dashboard de Actividad

## Objetivo
Crear un panel de control interactivo usando Astro, que muestre métricas clave y un historial de registros, evaluando la comprensión de jerarquía de vistas, modularidad y estructura de un proyecto completo.

---

## Decisiones Técnicas
- Se usa **Astro** por su enfoque en componentes ligeros y renderizado estático.
- Datos locales en TypeScript (`metrics.ts` y `registros.ts`) para fácil mantenimiento.
- Layout modular (`MainLayout.astro`) que contiene Sidebar y `<slot />` para páginas.
- Componentes reutilizables (`CardMetric`, `RegistroItem`) para consistencia visual.
- Estilos inline simples para prototipo funcional y responsive básico.

---

## Flujo de Datos
1. **Resumen (`index.astro`)**
   - Importa los datos de `metrics.ts`.
   - Cada métrica se pasa a `CardMetric` mediante **props**.
   - `CardMetric` renderiza la tarjeta con título y valor, con efecto hover.

2. **Registros (`registros.astro`)**
   - Importa los datos de `registros.ts`.
   - Cada registro se pasa a `RegistroItem` mediante **props**.
   - `RegistroItem` renderiza una fila en la tabla con usuario, acción, fecha y total.

3. **Layout y Sidebar**
   - `MainLayout` es el layout padre que contiene `Sidebar` y `<slot />`.
   - `Sidebar` permite navegar entre la página Resumen y la página Registros.

**Relación entre secciones:**
- `MainLayout` → Layout global.
- `Sidebar` → Navegación lateral.
- `index.astro` → Cards de métricas.
- `registros.astro` → Tabla de historial.
- Los datos fluyen de los archivos locales hacia los componentes hijos mediante **props**.

---

## Funcionalidades
- Tarjetas de métricas con efecto hover interactivo.
- Tabla de registros clara y ordenada.
- Navegación rápida entre Resumen y Registros mediante Sidebar.
- Modularidad para fácil escalabilidad.

---

## Aprendizajes
- Organización de un proyecto Astro con layouts y componentes reutilizables.
- Flujo de datos claro usando **props**.
- Separación de responsabilidades: layout, componentes, datos.
- Creación de una interfaz interactiva y funcional sin frameworks complejos.
