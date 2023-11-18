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

### Desde Emulador

- Características del dispositivo

| Dispositivo | CPU | Memoria | Versión android |
|--|--|--|--|
| Pixel 3A API 33 | 6 cpu.ncore | 1536 MB | 13 |

- Resultados

CPU

**MAIN**
![MAIN_Screenshot 2023-11-18 at 13 48 15](https://github.com/fanpay/vynils_mobile/assets/1879188/ee3b954e-9c72-4b4a-8003-cd0632836cfe)

**ANTES**

**DESPUES**
![Screenshot 2023-11-18 at 13 12 55](https://github.com/fanpay/vynils_mobile/assets/1879188/0db1abe6-f298-44d0-be25-05d13ced6db7)



MEMORIA


**MAIN**
![MAIN_Screenshot 2023-11-18 at 13 44 22](https://github.com/fanpay/vynils_mobile/assets/1879188/46b4f121-afda-4397-b287-044b9f66aeb7)
![MAIN_Screenshot 2023-11-18 at 13 46 41](https://github.com/fanpay/vynils_mobile/assets/1879188/18009413-6b97-4bd8-ba6d-adb4378e2789)


**ANTES**


**DESPUES**
![Screenshot 2023-11-18 at 13 05 47](https://github.com/fanpay/vynils_mobile/assets/1879188/b676207a-f30e-4041-9fbd-c33b97279f93)



ENERGIA

**MAIN**
![MAIN_Screenshot 2023-11-18 at 13 48 15](https://github.com/fanpay/vynils_mobile/assets/1879188/5903e5a0-8f13-433a-bce3-25ab39ce6528)


**ANTES**


**DESPUES**
![Screenshot 2023-11-18 at 13 16 11](https://github.com/fanpay/vynils_mobile/assets/1879188/49c7a48d-8279-403e-b994-5d35c434295a)

