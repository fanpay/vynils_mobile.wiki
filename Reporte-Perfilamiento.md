# Reporte del perfilamiento de la app

Se evidencia la realización de un perfilamiento de la aplicación usando el emulador de Android. En este perfilamiento se prueban las opciones de consulta de álbumes, artistas y coleccionistas antes y después de las micro-optimizaciones y el ajuste para caché.

Se realiza el perfilamiento a partir de las siguientes tres versiones:

| Versión | Rama | Descripción |
| --- | --- | --- |  
| Antes | feature/HU03-ConsultarListadoArtistas | Versión funcional antes de aplicar Micro-optimizaciones y Co-rutinas |
| Después |develop| Versión funcional después de aplicar Micro-optimizaciones y Co-rutinas |


## Flujo de prueba

1. Abrir aplicación
2. Listado de álbumes: realizar scroll hasta el último album
3. Seleccionar el primer álbum
4. Detalle de album: realizar scroll
5. Seleccionar "artistas" del menú inferior
6. Listado de artistas: realizar scroll hasta el último artista
7. Seleccionar el primer artista
8. Detalle de artista: realizar scroll a la descripción

## Desde Emulador

### Características del dispositivo

| Dispositivo | CPU | Memoria | Versión android |
|--|--|--|--|
| Pixel 3A API 33 | 6 cpu.ncore | 1536 MB | 13 |

## Resultados

<details open>
  <summary><b>RESUMEN</b></summary>

 -  **ANTES**
![Screenshot 2023-11-18 at 16 10 15](https://github.com/fanpay/vynils_mobile/assets/1879188/876feae0-fe92-418d-b913-6129678d12f9)


-  **DESPUÉS**
![Screenshot 2023-11-18 at 15 32 33](https://github.com/fanpay/vynils_mobile/assets/1879188/90e6af0d-bb93-4563-b4fe-1ff4e9d0b9fc)

</details>

<details open>
  <summary><b>CPU</b></summary>

-  **ANTES**
![Screenshot 2023-11-18 at 16 12 09](https://github.com/fanpay/vynils_mobile/assets/1879188/1da9d96c-c116-4a85-98b2-d0bf7222cce3)


-  **DESPUES**
![Screenshot 2023-11-18 at 15 33 14](https://github.com/fanpay/vynils_mobile/assets/1879188/3b93ba6f-f268-4b7e-a824-33ea2059ac9a)

-  **ANÁLISIS**

    * Frente a main, el uso de CPU se redujo significativamente.
    * Sin embargo, el consumo de cpu de la app es muy bajo, alrededor del 45% en su pico más alto, con tendencia entre el 10% y 15%, y el consumo de cpu de otros procesos llega a un pico de aproximadamente del 80% (que relacionamos a la carga generada por el perfilador), sin embargo en adelante el consumo de cpu es mínimo como la app.
    * Por lo anterior, interpretamos que el consumo de cpu por parte de la app tuvo un impacto significativo con las micro-optimizaciones

</details>


<details open>
  <summary><b>MEMORIA</b></summary>

-  **ANTES**
![BEFORE-Screenshot 2023-11-18 at 15 08 32](https://github.com/fanpay/vynils_mobile/assets/1879188/7bae7c9b-07a5-42c7-b6b6-cd94f0e9efe3)
![Screenshot 2023-11-18 at 16 22 41](https://github.com/fanpay/vynils_mobile/assets/1879188/af2478c5-964a-4902-8e9f-35a309599a74)

-  **DESPUES**
![Screenshot 2023-11-18 at 15 33 55](https://github.com/fanpay/vynils_mobile/assets/1879188/ffd26643-ad06-44ab-9407-8d9bd03788f0)
![Screenshot 2023-11-18 at 15 36 00](https://github.com/fanpay/vynils_mobile/assets/1879188/6f9b1a54-1e32-40d7-828e-adcd9e5cd562)

-  **ANÁLISIS**

    * El consumo de memoria de antes vs después, refleja una reducción gráfica significativa del consumo de memoria. Se observa que el tope de la memoria está 126MB en ambos casos. Sin embargo después, se observa una tendencia más alejada de los 126MB, aproximadamente rondando los 100Mb
    * Se observa una reducción de casi 15Mb, que representa una reducción de casi un 20% respecto a antes
    * No se observan diferencias significativas en la distribución de allocations, ni en el orden de los elementos que tienen mayor cantidad de asignaciones
    * Se observa una oportunidad para analizar en mayor detalle en la siguiente iteración e identificar nuevos candidatos de micro-optimización.
    * Se observa una reducción en el tiempo de la memoria utilizada con las micro-optimizaciones.
</details>


<details open>
  <summary><b>ENERGIA</b></summary>

-  **ANTES**
![BEFORE-Screenshot 2023-11-18 at 15 09 05](https://github.com/fanpay/vynils_mobile/assets/1879188/9289d1e9-6cf1-4110-ba81-2e9cb73713fe)


-  **DESPUES**
![Screenshot 2023-11-18 at 15 34 14](https://github.com/fanpay/vynils_mobile/assets/1879188/d72c9870-99cd-432b-a00f-b08da159c0ce)

-  **ANÁLISIS**

    * Se observa una reducción significativa del consumo de energía frente a las micro-optimizaciones. Hay un constante consumo bajo de energía.
    * Sin embargo, el consumo de energía es muy bajo, por lo cual interpretamos como una app óptima en consumo de energía, por lo cual no se esperan reducciones significativas

</details>

### **CONCLUSIONES**

-  La aplicación presenta un desempeño óptimo frente al consumo de red, cpu y energía
-  El comportamiento óptimo en energía, limita identificar cambios significativos en el desempeño al aplicar Micro-optimizaciones, lo cual no indica que las Micro-optimizaciones no sean efectivas, solo que la ventana de oportunidad es reducida en estos aspectos
-  El consumo de memoria y CPU son los aspectos que reflejan los valores más altos de consumo de la app, por lo cual es el aspecto donde se observó mayor reducción de consumo después de aplicar las Micro-optimizaciones
-  La memoria y los allocations, son los aspectos candidatos a guiar las próximas Micro-optimizaciones de mayor prioridad
