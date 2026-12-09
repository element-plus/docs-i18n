---
title: Theming
lang: es-ES
---

# Tema personalizado

Element Plus utiliza la metodología BEM en CSS con la finalidad de que pueda sobrescribir los estilos fácilmente. Pero si necesita reemplazar estilos a gran escala, p.ej. cambiar el color del tema de azul a naranja o verde, tal vez sobreescribirlos uno por uno no es una buena idea.

Proporcionamos cuatro maneras de cambiar las variables de estilo.

## Cambia el color del tema

Estos son ejemplos sobre temas personalizados.

- Importación completa: [elemento-plus-vite-starter](https://github. com/element-plus/element-plus-vite-starter)
- A demanda: [unplugin-element-plus/examples/vite](https://github. com/element-plus/unplugin-element-plus)

### Preview with the theme editor

Add `?themeEditor=true` to a documentation page URL, then open **Theme Editor** using the brush button in the bottom-right corner. The editor is also enabled during local development.

Choose a preset or edit the primary, success, warning, danger, and info colors. Changes are previewed on the page and saved in your browser. Click a shade or a primary color value (HEX, RGB, or HSB) to copy it, or use **Restore defaults** to reset the palette.

Use the switch in the drawer header to preview light and dark modes. Press **Enter** to apply a typed color. Closing the drawer returns keyboard focus to the brush button.

**Text contrast** compares black and white text on the primary color against the [WCAG AA minimum of 4.5:1 for normal text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). The info card automatically uses the more readable foreground. Inspect component states in the page preview when choosing application colors. The separate **APCA** section evaluates theme-colored text on a white background.

**Copy CSS** copies the base colors and their light/dark variants to the clipboard, ready to paste into your stylesheet. **Export CSS** downloads the same CSS as a file. Place the CSS after Element Plus styles in your application; dark variants use the `html.dark` selector.

**Import theme** accepts exported CSS or a JSON file with a `colors` object, for example:

```json
{
  "colors": {
    "primary": "#0075eb",
    "success": "#67c23a"
  }
}
```

Missing colors use Element Plus defaults. Invalid imports leave the current theme unchanged. Use `?themeEditor=false` to hide the editor, including during local development.

### Por variables SCSS

`theme-chalk` está escrito en SCSS. Puede encontrar las variables SCSS en [`packages/theme-chalk/src/common/var.scss`](https://github.com/element-plus/element-plus/blob/dev/packages/theme-chalk/src/common/var.scss).

:::warning

Utilizamos módulos sass ([sass:map](https://sass-lang.com/documentation/values/maps)...) y `@use` para refactorizar todas las variables SCSS. Y usar `@use` para todas las variables SCSS, resuelve el problema de salida duplicada causado por `@import`.

> [Introducción de los módulos Sass | CSS-TRICKS](https://css-tricks.com/introducing-sass-modules/)

Por ejemplo, usamos `$colors` como mapa para preservar diferentes tipos de colores.

`$notification` es un mapa donde todas las variables del componente `notification`.

En el futuro, escribiremos documentación para variables que pueden ser personalizadas para cada componente. También puede consultar directamente el código fuente [var.scss](https://github.com/element-plus/element-plus/blob/dev/packages/theme-chalk/src/common/var.scss).

:::

```scss
$colors: () !default;
$colors: map.deep-merge(
  (
    'white': #ffffff,
    'black': #000000,
    'primary': (
      'base': #409eff,
    ),
    'success': (
      'base': #67c23a,
    ),
    'warning': (
      'base': #e6a23c,
    ),
    'danger': (
      'base': #f56c6c,
    ),
    'error': (
      'base': #f56c6c,
    ),
    'info': (
      'base': #909399,
    ),
  ),
  $colors
);
```

### ¿Cómo anularlo?

Si su proyecto también utiliza SCSS, puede cambiar directamente las variables de estilo Element Plus. Cree un nuevo archivo de estilo, p. ej., `styles/element/index.scss`:

:::warning

Debería usar `@use 'xxx.scss' as *;` en lugar de `@import 'xxx.scss';`.

Debido a que el equipo de sass dijo que eliminarán `@import` eventualmente.

> [Sass: @use](https://sass-lang.com/documentation/at-rules/use) vs [Sass: @import](https://sass-lang.com/documentation/at-rules/import)

:::

```scss [styles/element/index.scss]
/* just override what you need */
@forward 'element-plus/theme-chalk/src/common/var.scss' with (
  $colors: (
    'primary': (
      'base': green,
    ),
  )
);

// If you just import on demand, you can ignore the following content.
// if you want to import all styles:
// @use "element-plus/theme-chalk/src/index.scss" as *;
```

Luego, en el archivo de entrada de su proyecto, importe este archivo de estilo en lugar del CSS construido por Element:

:::tip

Importe `element/index.scss` antes del scss de element-plus para evitar el problema de las variables mixtas sass porque necesitamos generar light-x para sus variables personalizadas.

:::

Cree un `element/index.scss` para combinar sus variables y variables de element-plus. (Si los importa en ts, no se combinarán.)

:::tip

Además, hay que distinguir su scss de las variables de los elementos scss. Si se combinan entre sí, cada actualización caliente de `element-plus` necesita compilar un gran número de archivos scss, lo que resulta ser un proceso lento.

:::

```ts [main.ts]
import { createApp } from 'vue'
import './styles/element/index.scss'
import ElementPlus from 'element-plus'
import App from './App.vue'

const app = createApp(App)
app.use(ElementPlus)
```

Si está utilizando vite, y desea personalizar el tema al importar bajo demanda.

Use `scss.additionalData` para compilar variables con scss de cada componente.

```ts [vite.config.ts]
import path from 'path'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
// You can also use unplugin-vue-components
// import Components from 'unplugin-vue-components/vite'
// import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'
// or use unplugin-element-plus
import ElementPlus from 'unplugin-element-plus/vite'

export default defineConfig({
  resolve: {
    alias: {
      '~/': `${path.resolve(__dirname, 'src')}/`,
    },
  },
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@use "~/styles/element/index.scss" as *;`,
      },
    },
  },
  plugins: [
    vue(),
    // use unplugin-vue-components
    // Components({
    //   resolvers: [
    //     ElementPlusResolver({
    //       importStyle: "sass",
    //       // directives: true,
    //       // version: "2.1.5",
    //     }),
    //   ],
    // }),
    // or use unplugin-element-plus
    ElementPlus({
      useSource: true,
    }),
  ],
})
```

Si está utilizando webpack, y desea personalizar el tema al importar bajo demanda.

```js [webpack.config.js]
// use unplugin-element-plus

import ElementPlus from 'unplugin-element-plus/webpack'

export default defineConfig({
  css: {
    loaderOptions: {
      scss: {
        additionalData: `@use "~/styles/element/index.scss" as *;`,
      },
    },
  },
  plugins: [
    ElementPlus({
      useSource: true,
    }),
  ],
})
```

### Por variables CSS

Las variables CSS son una característica muy útil, ya soportada por casi todos los navegadores. (IE: Wait?)

> Aprenda más de [Uso de propiedades personalizadas (variables) en CSS | MDN](https://developer. mozilla. org/es/docs/Web/CSS/Using_CSS_custom_properties)

Hemos utilizado variables css para reconstruir el sistema de estilo de casi todos los componentes.

:::tip

Es compatible con el sistema de variables SCSS. Utilizamos la función de SCSS para generar automáticamente variables CSS para su uso.

:::

Esto significa que puede cambiar dinámicamente variables individuales dentro del componente para personalizarlo mejor sin tener que modificar scss y recompilarlo.

> En el futuro, se escribirán en cada componente los nombres de variables y la documentación del rol de cada componente.

Como esto:

```css
:root {
  --el-color-primary: green;
}
```

Si sólo desea personalizar un componente en particular, simplemente añada estilos en línea para ciertos componentes individualmente.

```html
<el-tag style="--el-tag-bg-color: red">Tag</el-tag>
```

Por razones de rendimiento, es más recomendable personalizar las variables css bajo una clase que el global `:root`.

```css
.custom-class {
  --el-tag-bg-color: red;
}
```

#### RGB channel variables ^(2.14.10)

In both light and dark themes, Element Plus generates companion RGB channel variables for the base theme colors and shades `light-3`, `light-5`, `light-7`, `light-8`, `light-9`, and `dark-2`. Use them with `rgba()` to build translucent colors that follow the theme:

```css
/* Default light theme example:
   --el-color-primary-light-9-rgb: 236, 245, 255 */

.custom-class {
  /* 10% translucent primary */
  background-color: rgba(var(--el-color-primary-rgb), 0.1);
  /* translucent primary-light-9 */
  border-color: rgba(var(--el-color-primary-light-9-rgb), 0.5);
}
```

Sass color overrides also update their companion `-rgb` variables. If you set a shade to a CSS expression such as `var(--brand-shade)`, supply its RGB channels as a comma-separated list in the companion variable. Set it in the same theme scope and load it after the compiled theme stylesheet. For the page's dark theme, use `html.dark`. The compiled dark theme clears the light theme's RGB channels for that shade.

:::warning

Overriding a color CSS variable at runtime changes that variable alone. Set any shades and `-rgb` variables you use separately, or customize Sass colors at compile time.

:::

#### Use additional shades on demand

In addition to the shades in the default stylesheet, the Sass `$colors` map includes `light-1`, `light-2`, `light-4`, and `light-6`. Read the shade you need at build time. This example makes `var(--app-accent)` use the primary `light-4` shade from the active theme.

```scss
@use 'sass:map';
@use 'element-plus/theme-chalk/src/common/var.scss' as light;
@use 'element-plus/theme-chalk/src/dark/var.scss' as dark;

:root {
  --app-accent: #{map.get(light.$colors, 'primary', 'light-4')};
}

html.dark {
  --app-accent: #{map.get(dark.$colors, 'primary', 'light-4')};
}
```

#### Update CSS variables from JavaScript

```ts
// document.documentElement is global
const el = document.documentElement
// const el = document.getElementById('xxx')

// get css var
getComputedStyle(el).getPropertyValue(`--el-color-primary`)

// set css var
el.style['--el-color-primary'] = 'red'
```

Si desea una forma más elegante, compruebe esto. [useCssVar | VueUse](https://vueuse.org/core/usecssvar/)

## Shadow DOM ^(2.14.10)

Load `element-plus/theme-chalk/shadow/index.css` inside a shadow root to give it an independent theme. This stylesheet includes the component styles and both color schemes.

With Vite, import the stylesheet as a string with `?inline` and add it to the shadow root.

```ts
import theme from 'element-plus/theme-chalk/shadow/index.css?inline'

const host = document.createElement('div')
const shadowRoot = host.attachShadow({ mode: 'open' })
const style = document.createElement('style')
style.textContent = theme
shadowRoot.append(style)
document.body.append(host)
```

Add custom styles after the theme stylesheet and use `:host` to override its variables. See [Dark Mode](./dark-mode.md#shadow-dom) for dark mode overrides.

For popups such as Tooltip and Select, set `:teleported="false"` or pass an `HTMLElement` inside the shadow root to `append-to` so the popup uses the same theme.

To inherit theme variables from the surrounding page, load the regular `element-plus/dist/index.css` inside the shadow root and keep the page's theme styles in the document.
