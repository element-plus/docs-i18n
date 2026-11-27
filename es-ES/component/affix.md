---
title: Affix
lang: es-ES
---

# Affix

Fija el elemento a una posición límite si el scrolling del usuario va a sacarlo de la visualización.

## Uso básico

Por defecto, el componente se fijará en la parte superior de la página.

:::demo Puede establecer el atributo `offset` para cambiar la parte superior del desplazamiento; el valor por defecto es 0.

affix/basic

:::

## Contenedor

Mediante el atributo, `target` el elemento se mostrará solo dentro de los límites de su contenedor. Por lo tanto, será arrastrado por su contenedor si dicho contenedor queda fuera de la pantalla debido al scrolling del usuario.

:::demo Tenga en cuenta que el contenedor evita tener scrollbar.

affix/target

:::

## Posición fija

El componente affix proporciona dos posiciones fijas: `top` y `bottom`.

Puede establecer el atributo `position` para cambiar la posición arriba "top" o abajo "bottom". El valor predeterminado es `top`.

affix/posición

:::

## API

### Atributos

| Nombre               | Descripción                                                                                           | Tipo                            | Por defecto |
| -------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------- | ----------- |
| offset               | desplazamiento                                                                                        | ^[number]                       | 0           |
| position             | Posición del elemento fijo                                                                            | ^[enum]`'top' \| 'bottom'`     | top         |
| target               | contenedor del objetivo (selector CSS)                                                                | ^[string]                       | —           |
| z-index              | `z-index` de affix                                                                                    | ^[number]                       | 100         |
| teleported ^(2.13.0) | si el elemento es teletransportado, si es `true` será teletransportado a donde establezca `append-to` | ^[boolean]                      | false       |
| append-to ^(2.13.0)  | a qué elemento se agrega el elemento fijo.                                                            | ^[CSSSelector] / ^[HTMLElement] | body        |

### Eventos

| Nombre | Descripción                            | Tipo                                                                   |
| ------ | -------------------------------------- | ---------------------------------------------------------------------- |
| change | se dispara cuando cambia el estado.    | ^[Function]`(fixed: boolean) => void`                               |
| scroll | se dispara al hacer el desplazamiento. | ^[Function]`(value: { scrollTop: number, fixed: boolean }) => void` |

### Slots

| Nombre  | Descripción                           |
| ------- | ------------------------------------- |
| default | personaliza el contenido por defecto. |

### Expuesto

| Nombre     | Descripción                       | Tipo                       |
| ---------- | --------------------------------- | -------------------------- |
| update     | actualizar el estado manualmente  | ^[Function]`() => void` |
| updateRoot | actualiza información de rootRect | ^[Function]`() => void` |
