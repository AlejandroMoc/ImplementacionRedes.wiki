# Entrega Final
Implementación de redes de área amplia y servicios distribuidos

- [**A01424875**](mailto:a01424875@tec.mx) Marlon Yahir Martínez Chacón
- [**A01734997**](mailto:a01734997@tec.mx) Christian Flores Alberto
- [**A01735331**](mailto:a01735331@tec.mx) Sarai Santiago Lozano
- [**A01736353**](mailto:a01736353@tec.mx) Alejandro Daniel Moctezuma Cruz

## Índice

A continuación se listan los contenidos de la wiki. Puedes hacer clic para acceder a cada una de las secciones.

- [Descripción](https://github.com/AlejandroMoc/ImplementacionRedes/wiki#descripci%C3%B3n-del-proyecto)

- [Requisitos](https://github.com/AlejandroMoc/ImplementacionRedes/wiki#requisitos-del-proyecto)

- [Metodología](https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#metodolog%C3%ADa)

- [Solución propuesta](https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#soluci%C3%B3n-propuesta)

- [Condiciones](https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#condiciones)

- [Desarrollo] (https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#proceso-de-desarrollo)

- [Resultados](https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#resultados)

- [Conclusiones](https://github.com/AlejandroMoc/ImplementacionRedes/wiki/Proyecto#conclusiones)

## Descripción del proyecto

En este repositorio se presentan los procedimientos y documentación relativa al proyecto final del bloque de **Implementación de redes de área amplia y servicios distribuidos (Gpo. 502)** con los profesores Dulce María Vázquez Caro, Fabio Galo Domínguez, Rabi Soto Camacho y Emmanuel Torres Ríos. La entrega de este proyecto se dió el **xx de xx de 2025**.

El objetivo de este reto es utilizar los conocimientos y habilidades necesarios para realizar un sistema por medio de clusters y la conexión entre distintas máquinas (por medio de un switch). Esto con el fin de permitir el estudio de la ponderación del poder de procesamiento distribuido entre computadoras de distintas capacidades para poder comparar su rendimiento con el costo de renta de un servicio similar en compañías como AWS. Se hará uso del sistema maestro-esclavo, donde una computadora será la encargada de distribuir el rendimiento del procesamiento de 600 imágenes entre las distintas computadoras esclavas. Por lo tanto, se hará uso de los conceptos de procesamiento de información, paralelización, costo-beneficio y de distribución de almacenamiento y procesamiento.

Como herramientas empleadas se encuentra el uso de máquinas virtuales por medio de Oracle VirtualBox, así como un Switch.
Los elementos que garantizan los resultados que se esperan obtener es el reporte, mismo que contendrá la información de la ejecución.

## Requisitos del proyecto

- Sistema de dispositivos (computadoras) interconectados en una red por medio de un switch para el intercambio de información.
- Diseño e implementación de una arquitectura maestro-esclavo.

El procesamiento de imágenes será con las siguientes modificaciones:

- En escala de grises
- En espejo con respecto a la horizontal a color
- En espejo con respecto a la vertical a color
- En espejo con respecto a la horizontal en escala de grises
- En espejo con respecto a la vertical en escala de grises

Las imágenes se almacenarán con el nombre original y se les agregará una terminación específica que permita
identificar el tipo de procesamiento que se realizó. Se generará un reporte como un archivo de texto, en donde
se indica el no. de localidades totales leídas y escritas, así como los MIPS (millones de instrucciones por segundo).

- Servicio de alojamiento que permita la recopilación de datos, comunicación y generación de acciones.
- Programación, interconexión y puesta en operación de dispositivos.
- Análisis de requerimientos, planeación y administración del proceso de ejecución del sistema doméstico.
