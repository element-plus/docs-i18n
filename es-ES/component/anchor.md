---
title: Ancla
lang: es-ES
---

# Ancla

A través del punto de anclaje, usted puede encontrar rápidamente la posición del contenido de la información en la página actual.

## Uso Básico

El uso más básico

:::demo

anchor/basic

:::

## Modo Horizontal

Anclajes alineados horizontalmente

:::tip

Modo horizontal no soporta slots `sub-link`

:::

:::demo

anchor/horizontal

:::

## Contenedor de desplazamiento

Área de desplazamiento personalizada: Utiliza la propiedad `offset` para establecer el desplazamiento de anclaje; escucha el evento `link-click` y evita el comportamiento predeterminado del navegador, de modo que no se modifique el historial.

:::demo

anchor/scroll

:::

## Cambio de enlace del anclaje

Escuchando el cambio de enlace del anclaje.

:::demo

anchor/change

:::

## Tipo de subrayado

Establecer `type="underline"` para cambiar al tipo de texto subrayado.

:::demo

anchor/underline

:::

## Modo de fijación

Utiliza el componente affix para fijar el punto de anclaje dentro de la página.

:::demo

anchor/affix

:::

## API de Anclaje

### Atributos del ancla

| Propiedad                                                                     | Descripción                                                                              | Tipo                                                                                    | Por defecto |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ----------- |
| container                                                                     | Contenedor de desplazamiento                                                             | `string` \| `HTMLElement` \| `Window`                                                   | —           |
| offset                                                                        | Establece el desplazamiento del anclaje.                                 | `number`                                                                                | 0           |
| bound                                                                         | El desplazamiento del elemento a partir del cual se activa el enlace.    | `number`                                                                                | 15          |
| duration                                                                      | Establece la duración del desplazamiento del contenedor en milisegundos. | `number`                                                                                | 300         |
| marker                                                                        | Si se muestra el marcador.                                               | ^[boolean]                          | true        |
| type                                                                          | Establecer el tipo de ancla.                                             | ^[enum]`'default' \| 'underline'`   | `default`   |
| direction                                                                     | Establecer la dirección del ancla.                                       | ^[enum]`'vertical' \| 'horizontal'` | `vertical`  |
| select-scroll-top ^(2.9.2) | Desplazar si el enlace está seleccionado en la parte superior.           | ^[boolean]                          | false       |

### Eventos del ancla

| Nombre | Descripción                                                         | Tipo                                                                                                    |
| ------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| change | Llamada de retorno cuando cambia el step.           | ^[Function]`(href: string) => void`                 |
| click  | Se activa cuando el usuario hace clic en el enlace. | ^[Function]`(e: MouseEvent, href?: string) => void` |

### Exposiciones del ancla

| Nombre   | Descripción                                                       | Tipo                                                                                    |
| -------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| scrollTo | Desplazarse manualmente a la posición específica. | ^[Function]`(href: string) => void` |

### Slots del ancla

| Nombre  | Descripción                        |
| ------- | ---------------------------------- |
| default | Lista de componentes de AnchorLink |

### Atributos de AnchorLink

| Propiedad | Descripción                                         | Tipo     | Por defecto |
| --------- | --------------------------------------------------- | -------- | ----------- |
| title     | El texto del enlace de anclaje.     | `string` | —           |
| href      | La dirección del enlace de anclaje. | `string` | —           |

### Slots de AnchorLink

| Nombre   | Descripción                                         |
| -------- | --------------------------------------------------- |
| default  | El contenido del enlace de anclaje. |
| sub-link | Slots para enlaces secundarios.     |
