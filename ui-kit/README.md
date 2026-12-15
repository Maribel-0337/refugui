# UI Kit - Refugui Comunitario

## Descripción

Este UI Kit es una biblioteca de componentes visuales
reutilizables desarrollada para el sistema Refugui Comunitario.

Su objetivo es establecer una identidad visual uniforme
para las páginas del sistema de gestión de rescates animales.

Los componentes fueron desarrollados utilizando HTML5 y
CSS3 puro, sin frameworks externos.

## Tecnologías utilizadas

- HTML5
- CSS3
- Variables CSS
- Flexbox
- CSS Grid
- Media Queries

## Estructura del proyecto

```text
ui-kit/
├── index.html
├── style.css
└── README.md
```

## Componentes desarrollados

### 1. Botones

Se implementaron tres variantes de botones:

- Primario: acciones principales.
- Secundario: acciones complementarias.
- Peligro: acciones que requieren precaución.

También se incorporaron estados de interacción
`:hover`, `:focus-visible` y `:disabled`.

Ejemplo:

```html
<button class="btn btn-primario">
  Guardar
</button>
```

### 2. Formularios

Se desarrollaron estilos reutilizables para campos
de texto y listas desplegables.

Los formularios incluyen etiquetas, bordes redondeados,
espaciados y efectos visuales al recibir el foco.

Ejemplo:

```html
<div class="campo-formulario">
  <label for="nombre">Nombre:</label>
  <input type="text" id="nombre" name="nombre">
</div>
```

### 3. Tarjetas (Cards)

Las tarjetas permiten presentar información organizada
sobre los casos de rescate animal.

Incluyen bordes redondeados, sombras y efectos
de interacción mediante `:hover`.

Ejemplo:

```html
<article class="tarjeta">
  <h3>Caso RF-301</h3>
  <p>Categoría: Perro</p>
</article>
```

Para organizar varias tarjetas se utiliza
la clase `contenedor-tarjetas`.

### 4. Alertas (Badges)

Las etiquetas permiten identificar los niveles
de urgencia de los casos:

- Alta: rojo.
- Media: naranja.
- Baja: verde.

Ejemplo:

```html
<span class="badge badge-alta">
  Prioridad alta
</span>
```

## Diseño responsivo

El UI Kit incorpora Media Queries para adaptar
los componentes a diferentes tamaños de pantalla.

Se utiliza Flexbox para organizar los botones
y CSS Grid para distribuir las tarjetas.

Los componentes están diseñados para visualizarse
en computadoras, tablets y dispositivos móviles.

