## Reporte del perfilamiento de la app

Se evidencia la realización de un perfilamiento de la aplicación usando 3 dispositivos Android. En este perfilamiento se prueban las opciones de consulta de álbumes, artistas y coleccionistas antes y después de las micro-optimizaciones y el ajuste para caché.

Se realiza el perfilamiento a partir de las siguientes tres versiones:

| Versión | Rama | Descripción |
| --- | --- | --- |  
| SP1 | main | Versión Sprint 1 - antes de implementar co-rutinas |
| Antes | feature/HU03-ConsultarListadoArtistas-Corrutinas-Room | Versión funcional antes de aplicar Micro-optimizaciones |
| Después |develop| Versión funcional después de aplicar Micro-optimizaciones |


### Flujo de prueba

1. Abrir aplicación
2. Listado de álbumes: realizar scroll hasta el último album
3. Seleccionar el primer álbum
4. Detalle de album: realizar scroll
5. Seleccionar "coleccionistas" del menú inferior
6. Listado de coleccionistas: realizar scroll hasta el último coleccionista
7. Seleccionar "artistas" del menú inferior
8. Listado de artistas: realizar scroll hasta el último artista
9. Seleccionar el primer artista
10. Detalle de artista: realizar scroll a la descripción
