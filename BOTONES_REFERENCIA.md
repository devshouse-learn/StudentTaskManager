# 🎯 Botones y Funcionalidades - Referencia Rápida

## 📍 Ubicación de Botones

### NAVBAR (Barra Superior)
```
┌─────────────────────────────────────────────────────────────────┐
│  ✓ StudentTask  │  Pendientes: 5  │  Completadas: 3  │ Urgentes: 1 │
└─────────────────────────────────────────────────────────────────┘
```
**Función**: Información en tiempo real

---

### APP HEADER (Sección de Título)
```
┌────────────────────────────────┐  ┌──────────────┐
│  Mis Tareas                    │  │ ➕ Nueva     │
│  Organiza tus tareas académicas│  │   Tarea      │
└────────────────────────────────┘  └──────────────┘
```
**Función**: Crear nueva tarea

---

### FILTROS (Bajo el Header)
```
┌──────────────────────────────────────┐
│  [Todas: 8]  [Pendientes: 5]  [Completadas: 3]  │
└──────────────────────────────────────┘
```
**Función**: Filtrar tareas por estado

---

### TOOLBAR (Controles Avanzados)
```
┌────────────────────────────────────────────────────────┐
│ 🔍 [Buscar aquí...]  [📊 Ordenar] [📈 Estadísticas]   │
│                      [💾 Exportar] [🗑️ Limpiar]      │
└────────────────────────────────────────────────────────┘
```

---

## 🔘 Descripción de Cada Botón

### 1️⃣ ➕ NUEVA TAREA
- **Ubicación**: Esquina superior derecha
- **Color**: Azul gradiente
- **Función**: Abre formulario para crear nueva tarea
- **Acción**: Clic → Abre modal
- **Campos a Completar**:
  - Título (obligatorio)
  - Descripción (opcional)
  - Materia (opcional)
  - Prioridad (Alta/Media/Baja)
  - Fecha de entrega (obligatoria)

---

### 2️⃣ 🔍 BUSCAR
- **Ubicación**: Izquierda de la barra de herramientas
- **Función**: Busca en título, descripción y materia
- **Acción**: Escribe y filtra automáticamente
- **Ejemplo**: "Buscar 'matemáticas'" → muestra solo tareas de esa materia

---

### 3️⃣ 📊 ORDENAR (Dropdown)
- **Ubicación**: Barra de herramientas
- **Opciones**:
  - **Por Fecha**: Más próximas primero
  - **Por Prioridad**: Alta → Media → Baja
  - **Por Materia**: Alfabético
  - **Por Estado**: Pendientes primero
- **Acción**: Clic → Selecciona opción

---

### 4️⃣ 📈 ESTADÍSTICAS
- **Ubicación**: Barra de herramientas
- **Función**: Abre modal con datos completos
- **Muestra**:
  - Total de tareas
  - Completadas
  - Pendientes
  - Urgentes
  - Porcentaje de completitud
  - Barra de progreso visual
- **Acción**: Clic → Abre modal

---

### 5️⃣ 💾 EXPORTAR
- **Ubicación**: Barra de herramientas
- **Función**: Descarga todas las tareas en JSON
- **Archivo**: `tareas_AAAA-MM-DD.json`
- **Uso**: Backup o compartir
- **Acción**: Clic → Descarga archivo

---

### 6️⃣ 🗑️ LIMPIAR
- **Ubicación**: Barra de herramientas
- **Función**: Elimina TODAS las tareas completadas
- **Advertencia**: ⚠️ Acción irreversible
- **Confirmación**: Pide confirmación antes de ejecutar
- **Acción**: Clic → Confirmación → Elimina

---

## 🎴 TARJETAS DE TAREA

### En Cada Tarjeta:

```
┌──────────────────────────────────────────────────┐
│ ☐  Título de Tarea            [⚠️ Urgente] [🗑️]  │
│     📚 Materia                                    │
│                                                  │
│ Descripción de la tarea aquí...                 │
│                                                  │
│ 📅 15 nov, 14:30    [ALTA]                      │
│ ━━━━━━━━━━━━━━━━ 2/4 (Progreso)                 │
│          [▼ Ver detalles]                       │
└──────────────────────────────────────────────────┘
```

### Botones en Tarjeta:

#### ☐ Checkbox
- **Función**: Marcar/desmarcar completada
- **Visual**: Se vuelve verde ✓ cuando completada
- **Efecto**: Animación satisfactoria

#### 🗑️ Eliminar
- **Función**: Borra la tarea
- **Confirmación**: Automática
- **Recuperable**: No (úsalo con cuidado)

#### ▼ Ver Detalles
- **Función**: Expande sección de checklists
- **Muestra**: 
  - Lista de subtareas
  - Opción para agregar subtareas
  - Checkboxes para cada subtarea

---

## 📋 SECCIÓN DE DETALLES (Expandible)

```
┌────────────────────────────────┐
│ Tareas (Subtareas)              │
│                                 │
│ ☑ Leer la teoría               │
│ ☐ Resolver ejercicios 1-10     │
│ ☐ Resolver ejercicios 11-20    │
│ ☐ Revisar respuestas   [✕]     │
│                                 │
│ [Agregar nueva subtarea...] [➕] │
└────────────────────────────────┘
```

### En Detalles:

#### ☑/☐ Checkbox de Subtarea
- **Función**: Marcar subtarea completada
- **Visual**: Se tacha al completar
- **Progreso**: Actualiza barra de progreso

#### ✕ Eliminar Subtarea
- **Función**: Borra esa subtarea
- **Confirmación**: Automática

#### ➕ Agregar Subtarea
- **Función**: Escribe texto y agrega
- **Atajo**: Presiona Enter para agregar
- **Límite**: Sin límite de subtareas

---

## 📊 MODAL DE ESTADÍSTICAS

```
┌──────────────────────────────┐
│   📊 Estadísticas de Tareas  │
├──────────────────────────────┤
│ Total de Tareas        8     │
│ Completadas            3 ✓   │
│ Pendientes             5     │
│ Urgentes               1 ⚠️   │
│ Porcentaje             37%   │
│ ═════════════════════  37%   │
├──────────────────────────────┤
│        [Cerrar]              │
└──────────────────────────────┘
```

---

## 🔄 FLUJO TÍPICO DE USUARIO

```
1. INICIO
   ↓ Abre index.html
   ↓ Ve 2 tareas de ejemplo

2. CREAR TAREA
   ↓ Clic en "➕ Nueva Tarea"
   ↓ Completa formulario
   ↓ Clic "✓ Crear Tarea"

3. TRABAJAR EN TAREA
   ↓ Clic "▼ Ver detalles"
   ↓ Agrega subtareas
   ↓ Marca subtareas completadas

4. MONITOREAR
   ↓ Usa 🔍 Buscar
   ↓ Clic en 📈 Estadísticas
   ↓ Revisa progreso

5. FINALIZAR
   ↓ Marca tarea como ✓ Completa
   ↓ Clic 🗑️ Limpiar (opcional)
   ↓ 💾 Exportar si quieres backup
```

---

## ⚡ ATAJOS ÚTILES

| Acción | Atajo |
|--------|-------|
| Cerrar modal | ESC o click fuera |
| Agregar subtarea | Enter en campo |
| Buscar | Escribe en barra 🔍 |
| Ver estadísticas | Clic 📈 |
| Exportar datos | Clic 💾 |

---

## 🎨 INDICADORES VISUALES

### COLORES DE PRIORIDAD
- 🔴 **ALTA** (Naranja) - Urgentes
- 🔵 **MEDIA** (Azul) - Normal
- 🟢 **BAJA** (Verde) - Relajada

### BADGES DE ESTADO
- 🏷️ **URGENTE** - Vence en < 2 días
- 🏷️ **VENCIDA** - Pasó la fecha

### ANIMACIONES
- ✅ Checkmark al completar (satisfactorio)
- 🌊 Slide in de notificaciones
- ⬆️ Lift de tarjetas al hover

---

## 💡 TIPS PRO

1. **Organiza por materia** - Agrega la materia en cada tarea
2. **Usa prioridades** - Marca "Alta" para urgentes
3. **Divide en subtareas** - Las tareas grandes son menos abrumadoras
4. **Busca frecuentemente** - Encuentra rápidamente lo que necesitas
5. **Revisa estadísticas** - Monitorea tu progreso semanal
6. **Exporta regularmente** - Mantén backups de tus tareas

---

## ❓ PREGUNTAS FRECUENTES

**P: ¿Dónde se guardan mis tareas?**
R: En localStorage de tu navegador (localmente, sin servidor)

**P: ¿Puedo importar tareas?**
R: Próximamente en v1.2

**P: ¿Pierdo las tareas si limpio el navegador?**
R: Sí, guarda backups con el botón 💾

**P: ¿Funciona sin internet?**
R: Sí completamente

**P: ¿Es gratuito?**
R: Sí 100%

---

**¡Ahora estás listo para usar StudentTask al máximo! 🚀**
