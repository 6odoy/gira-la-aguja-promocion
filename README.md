# Gira la Aguja — Cuestionario de Influencias Vocacionales

Herramienta web de autoevaluación vocacional. El usuario responde 15 preguntas en escala Likert (1–5) y al final ve un gráfico de termómetros que muestra qué tanto lo influyen tres factores en su decisión de carrera: Familiar, Personal y Contextual.

---

## Cómo usar

El proyecto es un único archivo estático: `index.html`. No requiere servidor, base de datos ni dependencias externas.

Para probarlo localmente, abre `index.html` en cualquier navegador.  
Para publicarlo, súbelo a cualquier hosting estático (GitHub Pages, Vercel, Netlify, etc.).

---

## Flujo de la aplicación

```
Pantalla inicial (explicación de escala)
    → Botón "Empezar"
Cuestionario (1 pregunta a la vez)
    → El usuario selecciona un valor del 1 al 5
    → Botón "Siguiente" avanza (bloqueado hasta seleccionar)
    → En la última pregunta el botón dice "Ver resultados"
Pantalla de resultados
    → Tres termómetros: Familiar | Personal | Contextual
    → Texto con la categoría predominante
```

El estado vive en dos variables JavaScript:

- `respuestas` — array de `preguntas.length` enteros (inicia en 0, se actualiza al seleccionar).
- `preguntaActual` — índice de la pregunta visible.

---

## Lógica de puntuación

Cada pregunta pertenece a una categoría (`"Familiar"`, `"Personal"` o `"Contextual"`).  
Al mostrar resultados, se calcula el porcentaje de cada categoría así:

```
porcentaje = (suma de respuestas de la categoría) / (cantidad de preguntas × 5) × 100
```

Ejemplo: si las 5 preguntas Familiares suman 18 puntos → `18 / (5 × 5) × 100 = 72 %`.

El termómetro se llena hasta ese porcentaje. La categoría con el porcentaje más alto se declara influencia predominante.

---

## Estructura del array de preguntas

Todas las preguntas están en el array `preguntas` dentro del `<script>`:

```js
const preguntas = [
  { texto: "Texto de la pregunta", categoria: "Familiar" },
  // ...
];
```

Actualmente hay **15 preguntas**: 5 Familiar, 5 Personal, 5 Contextual.

---

## Cómo modificar el cuestionario

### Cambiar el texto de una pregunta

Busca la pregunta en el array `preguntas` y edita el campo `texto`.

### Agregar una pregunta

Agrega un objeto al array en la posición que quieras:

```js
{ texto: "Nueva pregunta aquí", categoria: "Personal" },
```

El progreso y el conteo (`Pregunta X de N`) se calculan automáticamente, no hay nada más que cambiar.

### Eliminar una pregunta

Borra la línea correspondiente del array. El cuestionario se ajusta solo.

### Cambiar o agregar una categoría

1. Agrega preguntas con la nueva categoría, p. ej. `categoria: "Social"`.
2. En `mostrarResultados()`, agrega las variables de suma/conteo/porcentaje siguiendo el mismo patrón de las tres existentes.
3. Agrega el HTML del termómetro (copia uno de los `<div style="position: relative;">` existentes en `#resultado`) y ponle un `id` nuevo.
4. En el script, apunta los nuevos `getElementById` a esos IDs y llena la altura del termómetro igual que los demás.
5. Agrega la nueva categoría al array `influencias` en `mostrarResultados()` para que compita por la posición predominante.

> **Recomendación:** Mantén el mismo número de preguntas por categoría para que los porcentajes sean comparables entre sí.

---

## Cómo cambiar la imagen/logo

El logo se muestra en la parte superior del formulario. Para reemplazarlo, cambia el archivo `logo-externado.png` por otro con el mismo nombre, o edita la etiqueta `<img>` en el `<div class="logo">` para apuntar a otro archivo.

## Cómo cambiar colores

El color verde `#1ead74` se usa en botones, títulos, barras y termómetros. Puedes hacer un buscar-y-reemplazar global de ese valor hexadecimal para cambiar el color principal de toda la interfaz.

---

## Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `index.html` | Toda la aplicación (HTML + CSS + JS en un solo archivo) |
| `logo-externado.png` | Logo del encabezado |
| `README.md` | Este documento |
