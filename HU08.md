## Detalle

Identificador | HU08
-- | --
Nombre | Asociar tracks con un álbum
Descripción | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo
Criterios de Aceptación | Desde la vista "Álbum", el usuario puede seleccionar la opción "Asignar tracks al álbum".
| | Se mostrará una lista con todos los tracks disponibles
| | Al lado de cada track, existirá un componente seleccionable (checkbox) para permitir al usuario seleccionar el track que desea agregar al álbum.
| | Existirá un botón llamado "Asociar tracks" que permitirá asociar todos los tracks seleccionados al álbum.
| | El botón "Asociar tracks" deberá permanecer inhabilitado cuando no se seleccione algún track.
| | Al asociar el/los track/s exitosamente, se notificará al usuario sobre el éxito de la operación y se le re-dirigirá la vista del álbum.
| | Si ocurre algún problema durante la asociación de/los track/s al álbum, se mostrará un mensaje de error y se devuelve a la vista del álbum.
|Mockups | MOCKUP
|Autor | Fabián Andrés Payan Meneses


## Tareas

Identificador de la tarea | Tareas | Estimación de horas
-- | -- | --
01 | Crear botón para asociar los tracks al álbum | 3
02 | Crear vista para listar los tracks del sistema | 3
03 | Definir la lógica para mostrar los tracks del sistema  | 5
04 | Implementar la lógica para enviar los datos al servicio correspondiente (API) | 3
05 | Realizar pruebas manuales e2e | 5
06 | Realizar test unitarios para pull request | 5
