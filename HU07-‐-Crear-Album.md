## Detalle

Identificador | HU07
-- | --
Nombre | Crear Album
Descripción | Como coleccionista quiero agregar un álbum al listado
Criterios de Aceptación | Desde la vista principal, el usuario puede seleccionar la opción "Crear Álbum".
| | Al crear el álbum, se debe proporcionar un nombre para el álbum. Este campo debe ser una cadena de texto (string). 
| | También se debe proporcionar una imagen para la cobertura del álbum. Este campo debe contener la ruta de esa imagen. Será una cadena de texto.
|| Se debe proporcionar el campo "estreno" y será de tipo fecha (date).
|| Se debe proporcionar el campo "descripción" y será una cadena de texto.
|| Se debe proporcionar el campo "género" y será una enumeración. Se elegirá desde un menú desplegable.
|| Se debe proporcionar el campo "etiqueta de registro" y será una enumeración. Se elegirá desde un menú desplegable.
|| Existirá un botón llamado "Crear Álbum" que permitirá almacenar el registro.
| | El botón "Crear Álbum" deberá permanecer inhabilitado cuando no se completen los campos obligatorios.
| | Al crear el álbum exitosamente, se notificará al usuario sobre el éxito de la operación y se le re-dirigirá al listado de álbumes.
| | Si ocurre algún problema durante la creación del álbum, se mostrará un mensaje de error y se devuelve al listado de álbumes.
|Mockups | MOCKUP
|Autor | Fabián Andrés Payan Meneses


## Tareas

Identificador de la tarea | Tareas | Estimación de horas
-- | -- | --
01 | Crear vista para el formulario de álbum | 5
02 | Definir la lógica para almacenar la información del álbum | 5
03 | Implementar la lógica para enviar los datos al servicio correspondiente (API) | 3
04 | Realizar pruebas manuales e2e | 5
05 | Realizar test unitarios para pull request | 5
06 | Crear item en el menu de la app, para acceder a la vista | 3

