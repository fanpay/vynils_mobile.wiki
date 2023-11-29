## Diseño arquitectónico

### Diagrama de contexto

<img width="642" height="550" alt="image" src="https://github.com/fanpay/vynils_mobile/assets/1879188/229dd6b1-94c2-49df-93c0-652fb9e8ad6b">

***

### Modelo conceptual

<img width="742" alt="image" src="https://github.com/fanpay/vynils_mobile/assets/1879188/c816f9f5-c741-47a9-8e64-7ff4a20bd4d0">

**Definición de clases:**

Concepto | Descripción
-- | --
Album | Disco musical
ALBUM_STATUS | Enumeración del estado de un álbum (Active,   Inactive)
Collector | Coleccionista registrado en la aplicación que   puede publicar y comentar álbumes
CollectorAlbum | Clase de asociación entre el coleccionista y el   álbum. Contiene información sobre los álbumes de coleccionista para venta o   intercambio, en particular el precio y el estado (disponible o no disponible)
Comment | Clase de asociación entre el coleccionista y el   álbum. Contiene información sobre el contenido del comentario y el rating del   álbum
GENRE | Enumeración de los géneros musicales (Classical,   Salsa, Rock, Folk)
Performer | Artista que puede ser bien o una banda (Band) o   un músico (Musician)
PerformerPrize | Clase de asociación entre el artista y el premio.   Guarda información sobre la fecha en la cual se le otorga el premio al   artista
Prize | Premio que es otorgado por una organización a un   artista
RECORD_LABEL | Enumeración de los sellos discográficos (Sony   Music, EMI, Discos Fuentes, Elektra, Fania Record)
Track | Pista musical del álbum


***

### Modelo de datos

<img width="442" alt="image" src="https://github.com/fanpay/vynils_mobile/assets/1879188/9dca9ad0-3bfa-4a92-9b4d-0ad61c919d13">


***

### Modelo de componentes

![diagramas-Componentes drawio](https://github.com/fanpay/vynils_mobile/assets/1879188/d65d9970-13d5-484c-85b1-42d51c3e049a)

***

### Diagrama de paquetes
![diagramas-Paquetes drawio](https://github.com/fanpay/vynils_mobile/assets/1879188/05f2c5f1-fff1-4be2-bad8-399f8fe2c74a)


***

### Modelo GUI

* [Wireframe de navegación](https://www.figma.com/proto/Tm6AoZp1eo7ANAPbX4bOBr/Apps-Mobil-Prototipo-Navegable?type=design&node-id=1-3&t=esrOBIALum8A5PiF-1&scaling=scale-down&page-id=0%3A1&mode=design)

* Diagrama GUI

![image](https://github.com/fanpay/vynils_mobile/assets/1879188/230c88d9-86bc-47b1-9794-7c5a0a2f7dd1)



***

### Documentación del BackEnd

* [Generalidades](https://misw-4104-web.github.io/GuiasProyecto/generalidades.html)
