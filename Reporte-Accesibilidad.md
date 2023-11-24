En esta sección se va a detallar el análisis de accesibilidad en la aplicación.

# Preparación
Para realizar el análisis de accesibilidad utilizamos la aplicación descargada en Google Store: `Accessibility Scanner`

![Screenshot 2023-11-23 at 17 33 31](https://github.com/fanpay/vynils_mobile/assets/1879188/048d40c0-bd7f-4186-b897-f1f39937dfe6)

# Habilitar funcionalidad

Para poder utilizar esta opción se procedió a ir `Accessibility Scanner` y habilitar dicha funcionalidad

![240453895-7a7bae63-c9d6-4951-908e-65d327dec918](https://github.com/fanpay/vynils_mobile/assets/1879188/0335af66-ba68-41cb-8d9c-59c23a37f695)

# Implementación en la App

## Álbumes

Al validar en la sección de lista de Álbumes evidenciamos las siguientes indicaciones de accesibilidad:

<img width="333" alt="Screenshot 2023-11-23 at 23 41 29" src="https://github.com/fanpay/vynils_mobile/assets/1879188/c7b259f6-cf1b-45ef-8085-16d55e9a22d6">


***

### Tabla de problemas de accesibilidad y soluciones


| Componente | Problema de accesibilidad | Solución |
| ------------- | ------------- | ------------- |
| ToolBar  | ![Screenshot 2023-11-23 at 23 20 49](https://github.com/fanpay/vynils_mobile/assets/1879188/c33a8088-8f0d-4e77-bc5b-ca89aac5ad05)  | Para resolver este problema, se cambió la altura del Toolbar a wrap_content en lugar de ?attr/actionBarSize. Además, se aseguró de que el TextView dentro de la Toolbar no tenga un tamaño de texto escalable (utilizando sp para definir el tamaño del texto). ![Screenshot 2023-11-24 at 00 13 07](https://github.com/fanpay/vynils_mobile/assets/1879188/c7fc32ea-5e5b-4a2c-a167-4a5775672368)| 
| Title ToolBar  | ![Screenshot 2023-11-23 at 23 18 44](https://github.com/fanpay/vynils_mobile/assets/1879188/ca6fbebc-1481-4432-8544-bcfdb6b34461)  | El título en el componente ToolBar y en la barra de navegación inferior (BottomNavigationView) son iguales. Se cambió este dato para mostrar un valor diferente en cada componente. ![Screenshot 2023-11-24 at 00 38 49](https://github.com/fanpay/vynils_mobile/assets/1879188/cf5e09d1-f834-4767-9bb5-5a11f07b9f95)|
| CardView | ![Screenshot 2023-11-23 at 23 20 17](https://github.com/fanpay/vynils_mobile/assets/1879188/2d8f81d7-8ef2-4aaf-a1f0-e6208ba547a4)| El problema es porque se está obteniendo dinámicamente la imagen del álbum (@{album.cover}), y varias instancias del diseño estén usando la misma descripción porque la imagen del álbum es la misma. Para abordar esto, se agregó información adicional a la descripción para que cada instancia tenga una descripción única. Puedes utilizar información específica del álbum, se agregó el nombre del álbum para hacer el identificador único. ![Screenshot 2023-11-24 at 00 21 28](https://github.com/fanpay/vynils_mobile/assets/1879188/bc7503bd-8f29-4c00-9195-867e1c82dd73)|
| Title CardView | ![Screenshot 2023-11-23 at 23 20 31](https://github.com/fanpay/vynils_mobile/assets/1879188/aedb8153-49b0-4ead-a283-39c3512a3be9) | El error de accesibilidad presentado significa que se está utilizando un `TextView` con una altura fija pero con texto que puede cambiar de tamaño. Se cambió la altura del `TextView` a `wrap_content`, el ancho se redujo a `0dp` y se fijo en un 80%. Adicional, se agregó un tamaño específico al texto en `17sp`. ![Screenshot 2023-11-24 at 00 21 40](https://github.com/fanpay/vynils_mobile/assets/1879188/853df55e-fa52-4698-9cd5-2171684a6ea4)|

***

### Solución

Al solucionar todos los problemas de accesibilidad presentados, se mostró la siguiente pantalla.

<img width="331" alt="Screenshot 2023-11-24 at 00 38 02" src="https://github.com/fanpay/vynils_mobile/assets/1879188/d60c9190-1240-4682-957d-8b2200594675">



