---
title: Autocomplete
lang: es-ES
---

# Autocompletado

Puede obtener algunas sugerencias basadas en la entrada actual.

## Uso básico

El componente Autocompletar proporciona sugerencias de entrada.

:::demo El atributo `fetch-suggestions` es un método que devuelve sugerencias de entrada. En este ejemplo, `querySearch(queryString, cb)` devuelve sugerencias a Autocompletar vía `cb(data)` cuando las sugerencias están listas.

autocomplete/autocomplete

:::

## Template personalizado

Personalice cómo se muestran las sugerencias.

:::demo Utilice `scoped slot` para personalizar los elementos de sugerencias. En el scope, puede acceder al objeto de sugerencia mediante la clave `item`.

autocomplete/autocomplete-template

:::

## Búsqueda remota

Búsqueda de datos desde el servidor.

:::demo

autocomplete/remote-search

:::

## Carga personalizada ^(2.5.0)

Sobrescribir el contenido de carga

:::demo

autocomplete/custom-loading

:::

## Encabezado y pie de página personalizados ^(2.10.6)

Puede personalizar tanto el encabezado como el pie del menú desplegable usando slots.

:::demo Usar slot para personalizar el contenido.

autocomplete/custom-header-footer

:::

## API

### Atributos

| Nombre                               | Descripción                                                                                                                                    | Tipo                                                                                          | Por defecto  |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------ |
| model-value / v-model                | valor enlazado                                                                                                                                 | ^[string]                                                                                     | —            |
| placeholder                          | el placeholder del autocompletado                                                                                                              | ^[string]                                                                                     | —            |
| clearable                            | si desea mostrar el botón de borrar                                                                                                            | ^[boolean]                                                                                    | false        |
| disabled                             | si el autocompletado está deshabilitado                                                                                                        | ^[boolean]                                                                                    | false        |
| value-key                            | nombre clave del objeto de sugerencia para mostrar en el input                                                                                 | ^[string]                                                                                     | value        |
| debounce                             | retraso de desconexión al teclear, en milisegundos                                                                                             | ^[number]                                                                                     | 300          |
| placement                            | posición del menú emergente                                                                                                                    | ^[enum]`'top' \| 'top-start' \| 'top-end' \| 'bottom' \| 'bottom-start' \| 'bottom-end'` | bottom-start |
| fetch-suggestions                    | un método para obtener sugerencias del input. Cuando las sugerencias están listas, invoca `callback(data:[])` para devolverlas a Autocompletar | ^[array] / ^[Function]`(queryString: string, callback: callbackfn) => void`                | —            |
| trigger-on-focus                     | si mostrar sugerencias cuando el input tenga el foco                                                                                           | ^[boolean]                                                                                    | true         |
| select-when-unmatched                | si se quiere emitir un evento `select` cuando no hay coincidencia de autocompletado                                                            | ^[boolean]                                                                                    | false        |
| name                                 | como `name` en el input nativo                                                                                                                 | ^[string]                                                                                     | —            |
| aria-label ^(a11y) ^(2.7.2)          | Atributo nativo `aria-label`                                                                                                                   | ^[string]                                                                                     | —            |
| hide-loading                         | si se oculta el icono de load en la búsqueda remota                                                                                            | ^[boolean]                                                                                    | false        |
| popper-class                         | nombre de clase personalizado para el menú desplegable de autocompletado                                                                       | ^[string] / ^[object]                                                                         | ''           |
| popper-style ^(2.11.4)               | estilo personalizado para el menú desplegable de autocompletado.                                                                               | ^[string] / ^[object]                                                                         | —            |
| popper-options ^(2.14.0)             | [parámetros popper.js](https://popper.js.org/docs/v2/)                                                                                         | ^[object]refer to [popper.js](https://popper.js.org/docs/v2/) doc                             | {}           |
| show-arrow ^(2.14.0)                 | si el menú desplegable tiene una flecha.                                                                                                       | ^[boolean]                                                                                    | true         |
| teleported                           | si el desplegable de selección se teletransporta al body                                                                                       | ^[boolean]                                                                                    | true         |
| append-to ^(2.9.9)                   | qué menú desplegable se añade.                                                                                                                 | ^[CSSSelector] / ^[HTMLElement]                                                               | —            |
| highlight-first-item                 | si por defecto se destacara el primer elemento en las sugerencias de búsqueda remota                                                           | ^[boolean]                                                                                    | false        |
| fit-input-width                      | si el ancho del desplegable es el mismo que el del input                                                                                       | ^[boolean]                                                                                    | false        |
| popper-append-to-body ^(deprecated)  | si añadir el menú desplegable al body. Si la posición del desplegable es incorrecta, puede intentar establecer esta propiedad a false          | ^[boolean]                                                                                    | false        |
| loop-navigation ^(2.11.4)            | si la navegación por teclado recorre el contenido de forma cíclica, desde el final hasta el principio.                                         | ^[boolean]                                                                                    | true         |
| [input props](./input.md#attributes) | —                                                                                                                                              | —                                                                                             | —            |

### Eventos

| Nombre | Descripción                                                              | Tipo                                                      |
| ------ | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| blur   | se dispara cuando el input pierde el foco.                               | ^[Function]`(event: FocusEvent) => void`               |
| focus  | se dispara cuando el input obtiene el foco.                              | ^[Function]`(event: FocusEvent) => void`               |
| input  | se dispara cuando el valor del input cambia.                             | ^[Function]`(value: string \| number) => void`        |
| clear  | se dispara cuando el input se borra haciendo clic en el botón de borrar. | ^[Function]`() => void`                                |
| select | se dispara cuando se hace clic en una sugerencia                         | ^[Function]`(item: Record<string, any>) => void` |
| change | se dispara cuando el icono dentro del valor de entrada cambia            | ^[Function]`(value: string \| number) => void`        |

### Slots

| Nombre           | Descripción                                           | Tipo                                           |
| ---------------- | ----------------------------------------------------- | ---------------------------------------------- |
| default          | Contenido personalizado para el input de sugerencias. | ^[object]`{ item: Record<string, any> }` |
| header ^(2.10.6) | contenido en la parte superior del menú desplegable.  | -                                              |
| footer ^(2.10.6) | contenido en la parte inferior del menú desplegable.  | -                                              |
| prefix           | contenido como prefijo del input                      | -                                              |
| suffix           | contenido como sufijo del input                       | -                                              |
| prepend          | contenido a anteponer al input                        | -                                              |
| append           | contenido para añadir después del input               | -                                              |
| loading ^(2.5.0) | Sobrescribir el contenido de carga                    | -                                              |

### Expuesto

| Nombre           | Descripción                                      | Tipo                                                         |
| ---------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| activated        | si se activa el autocompletado                   | ^[object]`Ref<boolean>`                                |
| blur             | quita el foco en el input                        | ^[Function]`() => void`                                   |
| close            | contraer lista de sugerencias                    | ^[Function]`() => void`                                   |
| focus            | coloca el foco en el elemento                    | ^[Function]`() => void`                                   |
| handleSelect     | se dispara cuando se hace clic en una sugerencia | ^[Function]`(item: any) => Promise<void>`           |
| handleKeyEnter   | manejar evento de entrada de teclado             | ^[Function]`() => Promise<void>`                    |
| highlightedIndex | el índice del elemento actualmente destacado     | ^[object]`Ref<number>`                                 |
| highlight        | destacar un elemento en una sugerencia           | ^[Function]`(itemIndex: number) => void`                  |
| inputRef         | instancia del componente el-input                | ^[object]`Ref<ElInputInstance>`                        |
| loading          | indicador de carga de búsqueda remota            | ^[object]`Ref<boolean>`                                |
| popperRef        | instancia del componente el-tooltip              | ^[object]`Ref<ElTooltipInstance>`                      |
| suggestions      | obtener resultados de sugerencias                | ^[object]`Ref<record<string, any>[]>`            |
| getData ^(2.8.4) | carga la lista de sugerencias.                   | ^[Function]`(queryString: string) => Promise<void>` |
