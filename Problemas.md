# 💡 PROBLEMAS DEL SEGUNDO TRABAJO TEÓRICO #

***

## INTRODUCCIÓN Y PLANIFICACIÓN

En este segundo trabajo de teoría y práctica de ISO 2, vamos ha realizar tres problemas propuestos. Para realizarlos, hemos distribuido el grupo en tres parejas, en la que cada uno hara una parte de cada problema, quedando asi:

- Ismael Serrano Usero y Ainhoa Sánchez Esteban (Pareja 1) realizarán la implementacion del problema 1, luego el diseño de los casos de prueba del problema 3, y la implementacion de los casos de prueba del problema 2
- David Ruiz Sánchez y Manuel Porrero Sierra (Pareja 2) realizarán la implementacion del problema 2, luego el diseño de los casos de prueba del problema 1, y la implementacion de los casos de prueba del problema 3
- Jesús Márquez Duque y Carlos Salgado Rojas (Pareja 3) realizarán la implementacion del problema 3, luego el diseño de los casos de prueba del problema 2, y la implementacion de los casos de prueba del problema 1

![Imagen de WhatsApp 2025-11-17 a las 16 16 01_b95ddaec](https://github.com/user-attachments/assets/6b375bf3-cc05-4ecd-98d7-dd3796ea6933)

<div align="center">

| Repositorio del problema |
| :------: |
| [Problema 1](https://github.com/ismapisma04/ISO25-ISO2-BC02/wiki/Problemas#%EF%B8%8F-problema-1) |
| [Problema 2](https://github.com/ismapisma04/ISO25-ISO2-BC02/wiki/Problemas#%EF%B8%8F-problema-2) |
| [Problema 3](https://github.com/ismapisma04/ISO25-ISO2-BC02/wiki/Problemas#%EF%B8%8F-problema-3) |

</div>

***

## ☑️ PROBLEMA 1 

### **Enunciado**
Se trata de escribir y probar un método que, aceptando un objeto de tipo fecha devuelva si pertenece a un año bisiesto. En caso de que se les pasen números negativos o letra se tiene que lanzar una excepción que indique esta situación. Valore la posibilidad de realizar estas comprobaciones a nivel de constructor, pero usando los métodos que aseguran el encapsulamiento. Además, complete lo que se necesite para incluir los siguientes aspectos:
- La interfaz de usuario será en línea de comando. Desarrolle un componente con las clases y métodos específicos para leer de teclado enteros, dobles, cadenas de caracteres, fechas y que pueda escribir en pantalla cadenas de caracteres, y números.
- Utilice excepciones en aquellos puntos del programa donde sea necesario controlar el flujo del programa.
- No acople las clases de dominio con interfaz de usuario (p.ej. no genere salidas por pantalla en las clases de la lógica de dominio)

### **Implementación del pseudocódigo**
Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (06/12/2025)

Para realizar la implementación del problema 1, se ha usado Eclipse para realizar el código del programa en Java. Para ello, se han creado tres clases:
- **Clase Fecha:**  Esta clase contiene los atributos, getters, setters y funciones necesarias para saber si el año introducido es bisiesto o no

<img width="832" height="493" alt="image" src="https://github.com/user-attachments/assets/52ad9b23-41ec-46a4-b1ff-dacdbc158ae7" />

- **Clase Consola:** Esta clase contiene el control de excepciones del programa, así como los escáneres que obtienen el año introducido

<img width="1042" height="834" alt="image" src="https://github.com/user-attachments/assets/a84a05eb-2b3c-48d6-8541-56d7d546205f" />

- **Clase main:** Esta es la clase principal del programa

<img width="711" height="646" alt="image" src="https://github.com/user-attachments/assets/4dabdeb0-8a2a-4d2a-a848-c5224c8d1ac5" />

### **Diseño de casos de prueba**


### **Implementación de las pruebas**


***

## ☑️ PROBLEMA 2

### **Enunciado**
Se requiere diseñar un algoritmo que, a partir de los datos de viajes de un cliente potencial de aerolíneas (edad, frecuencia de viajes, tipo de viajero, preferencia de clase elegida, destino preferido, disponibilidad financiera y posibilidad de viajar con de niños), determine el tipo de tarifa más adecuada:
1. Si el cliente es menor de edad, y realiza al menos 6 vuelos al año, el tipo de tarifa que se le puede ofrecer es “Pajarillo” (con un descuento de 10% sobre el precio del vuelo).
2. Si el cliente tiene entre 18 y 25 años y está estudiando en una universidad en otra ciudad, desplazándose en clase turista del domicilio familiar al menos una vez al mes durante los meses del curso entre ambas ciudades, se le ofrecerá la tarifa “Gorrión” (con un descuento del 15% sobre el precio del vuelo).
3. Si el cliente tiene entre 18 y 25 años, y si ha empezado a trabajar, pero vive aun con sus padres, y realiza al menos tres viajes de placer al año en clase turista se le ofrecerá la tarifa “Viaja ahora que puedes” (con un descuento del 5% sobre el precio del vuelo); por el contrario, si ya no vive con sus padres, se le ofrecerá la tarifa “Atreviéndose a saltar del Nido” (con un descuento del 25% sobre el precio del vuelo).
4. Si es mayor de 25 años, tiene unos ingresos superiores a 20.000 € pero menores que 35.000 y realiza al menos 6 viajes al año en clase turista a destinos dentro de Europa se le puede ofrecer la tarifa “Conoce Europa” (con un descuento del 15% sobre el precio del vuelo) y si viaja con niños (menores de 12 años), se le puede ofrecer la tarifa “Conoce Europa con tus peques” (con un descuento del 10% sobre el precio de cada uno de los billetes).
5. Si es mayor de 25 años, tiene unos ingresos superiores a 35.000 € y realiza al menos 6 viajes al año en clase business a destinos en Asia o América se le puede ofrecer la tarifa “Conoce el Mundo” (con un descuento del 20% sobre el precio del vuelo). Y si viaja con niños (menores de 12 años), se le puede ofrecer la tarifa “Conoce el Mundo con tus peques” (con un descuento del 10% sobre el precio de cada uno de los billetes).

Se supone que no puede haber ambigüedades en el tipo de oferta que se le puede ofrecer a un determinado cliente. Si las encontrara, escriba las suposiciones y excepciones que considere más adecuadas.

### **Implementación del pseudocódigo**
Realizado por: Ainhoa Sánchez Esteban e Ismael Serrano Usero (02/12/2025)

Para realizar la implementación del problema 2, se ha usado Eclipse para realizar el código del programa en Java. Para ello, se han creado dos clases:
- **Clase Cliente:** Esta clase contiene los atributos, getters y setters necesarios para determinar la mejor tarifa para viajar

<img width="1098" height="742" alt="image" src="https://github.com/user-attachments/assets/8e4f9ba8-621a-4eb5-bcea-218309d81b61" />
<img width="557" height="794" alt="image" src="https://github.com/user-attachments/assets/5db15442-9c30-4fa4-bcfe-b960f42433f0" />
<img width="1056" height="129" alt="image" src="https://github.com/user-attachments/assets/8870b013-ed9e-4d1c-bd6a-17a528704951" />

- **Clase determinarTarifa:** Esta clase contiene la funcion con las operaciones necesarias para determinar la mejor tarifa para viajar, y la función principal

<img width="876" height="673" alt="image" src="https://github.com/user-attachments/assets/3ca9dd03-e63f-4c0b-9186-3b97dafb5b33" />
<img width="886" height="218" alt="image" src="https://github.com/user-attachments/assets/2f51691e-510f-44e3-8e23-9285bef7e19e" />
<img width="1138" height="563" alt="image" src="https://github.com/user-attachments/assets/e9bdf971-1bae-4f00-9c2c-a51dd9eb23ea" />

### **Diseño de casos de prueba**

#### > Unidades de prueba

* Clase principal: determinarTarifa
* Método a probar: asignarTarifa
* Clases objeto:
                  * Cliente.java

#### > Variables a tener en cuenta




### **Implementación de las pruebas**


***

## ☑️ PROBLEMA 3

### **Enunciado**
Una empresa de aventuras quiere que desarrollemos una aplicación que genere una recomendación sobre las actividades lúdicas que ofrecen en función de las condiciones meteorológicas, del estado de salud de los potenciales clientes y de las características de los espacios donde se puede disfrutar de las actividades de ocio. Para ello se tendrá en cuenta los siguientes aspectos:
- Si la persona está en plenas facultades físicas y no ha tenido síntomas de enfermedades infeccionas en las dos últimas semanas, puede realizar cualquiera de las actividades ofrecidas. En otro caso no podrá realizar ninguna actividad.
- Si la temperatura meteorológica está por debajo de 0 grados, la humedad relativa es menor que 15%, y hay precipitaciones de nieve o de agua, entonces lo mejor es quedarse en casa.
- Si la temperatura meteorológica está por debajo de 0 grados, la humedad relativa es menor que 15%, y no hay precipitaciones de nieve o de agua, se puede elegir las actividades relacionadas con esquiar, si no se supera el aforo permitido por la legislación pertinente.
- Si la temperatura meteorológica está entre 0 y 15 grados, y no hay precipitaciones de agua, entonces es posible realizar algunas de las actividades relacionadas con senderismo o escalada, si no se supera aforo del espacio previsto.
- Si la temperatura meteorológica está entre 15 y 25 grados, no llueve, y no está nublado y no hay una humedad relativa superior al 60%, entonces se puede realizar cualquier actividad del catálogo de primavera, verano u otoño.
- Si la temperatura meteorológica está entre 25 y 35 grados, y no llueve, la recomendación es realizar las actividades culturales, o gastronómicas, respetando los aforos correspondientes).
- Si la temperatura meteorológica es mayor que 30 grados, y no llueve, la recomendación es irse a la playa o a la piscina. La piscina no puede superar el aforo permitido.

### **Implementación del pseudocódigo**
Realizado por: Jesús Márquez Duque y Carlos Salgado Rojas (01/12/2025)

Para realizar la implementación del problema 3, se ha usado Eclipse para realizar el código del programa en Java. Para ello, se han creado cinco clases:
- **Clase Usuario:** Esta clase contiene los atributos, getters y setters relacionados con el usuario

<img width="608" height="708" alt="image" src="https://github.com/user-attachments/assets/9a5dd3e4-80ef-42dc-a31a-f7bc3375d3a1" />

- **Clase Instalaciones:**  Esta clase contiene los atributos, getters y setters relacionados con las instalaciones

<img width="390" height="468" alt="image" src="https://github.com/user-attachments/assets/58dcfc56-500c-4b18-b1d4-2eb876221228" />

- **Clase Clima:** Esta clase contiene los atributos, getters y setters relacionados con el clima

<img width="953" height="762" alt="image" src="https://github.com/user-attachments/assets/78175815-2faf-4615-b5f6-a8a6bf17d108" />
<img width="461" height="628" alt="image" src="https://github.com/user-attachments/assets/7b6bc0a3-4c27-43fc-a294-8b706a517f32" />

- **Clase Recomendacion:** Esta clase realiza las operaciones necesarias para elegir la mejor recomendacion para el usuario

<img width="1238" height="757" alt="image" src="https://github.com/user-attachments/assets/f1ec7b4f-97cb-4fa2-88da-89428cc11bef" />
<img width="1075" height="389" alt="image" src="https://github.com/user-attachments/assets/244b40c9-4f2b-415d-a90b-63c49d405a41" />

- *Clase main:** Esta es la clase principal del programa

<img width="478" height="199" alt="image" src="https://github.com/user-attachments/assets/b7e0bbb5-8629-4235-ba92-22193310b062" />

### **Diseño de casos de prueba**


### **Implementación de las pruebas**

