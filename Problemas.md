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

Realizado por: Ismael Serrano Usero y Ainhoa Sánchez Esteban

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

Realizado por: Jesús Márquez Duque y Carlos Salgado Rojas

#### > UNIDADES DE PRUEBA

* Clase principal: determinarTarifa
* Método a probar: asignarTarifa
* Clases objeto:
                  * Cliente.java

#### > VARIABLES A TENER EN CUENTA

Para probar el método asignarTarifa, vamos a tener, como métodos de interés, los getters de la clase objeto Cliente:
* **cliente.getEdad() (Entero):** Indica la edad que tiene el cliente
* **cliente.getFreqViajes() (Entero):** Indica la frecuencia que tiene el cliente para hacer viajes
* **cliente.getTipViajero() (String):** Indica el estado civil del cliente que viaja
* **cliente.getPrefClase() (String):** Indica el tipo de asiento del cliente que viaja
* **cliente.getDestino() (String):** Indica el destino que desea el cliente
* **cliente.getDispFinanciera() (Double):** Indica la disponibilidad financiera del cliente 
* **cliente.isViajarConNiños() (Boolean):** Indica si el cliente viaja con niños o no

#### > VALORES DE LOS CASOS DE PRUEBA


<div align=center>


Variables | Clases   de equivalencia | Conjuntos   de valores | Conjetura   de errores | Valores   totales
-- | -- | -- | -- | --
cliente.getEdad() | (-∞,18),   [18,25], (25, +∞) | -1,10,18,20,25,   30, 85 | 110 | 8
cliente.getFreqViajes() | (-∞, 3),   [3,6), [6,9) [9, +∞) | -1, 0, 3,   5, 6, 8, 9, 11, 20 | 30 | 10
cliente.getTipViajero() | {Vive   solo} | “Vive con   sus padres”, “Estudiante”, “Trabajador”, “Independiente” | “ ” | 5
cliente.getPrefClase() | {Business} | “Turista”,   “Business” | “ ” | 3
cliente.getDestino() | {Asia} | “Asia”,   “Europa”, “América” | “ ” | 4
cliente.getDispFinanciera() | (-∞,   20000], (20000, 35000), (35000, +∞) | -10000, 0,   20000, 30000, 35000, 40000, 90000 | 100000 | 8
cliente.isViajarConNiños() | Con   niños/Sin niños | True/False | Null | 3



</div>

#### > CÁLCULO MÁXIMO DE CASOS DE PRUEBA

Para diseñar los casos de prueba, vamos a usar las siguientes estrategias:
* **Each use:** 
          *Consiste en cubrir cada valor de una variable con todos los valores de las otras variables, pero sin repetir combinaciones
          * El número máximo de casos de prueba en este enfoque es el valor máximo de los valores de las variables consideradas
          * Por lo tanto, tendremos 10 casos de prueba
* **Pairwise:** 
          * Consiste en buscar todas las combinaciones posibles de pares de valores entre las variables
          * El número máximo de casos de prueba se obtiene multiplicando los dos valores máximos de los números de valores de las variables
          * Por lo tanto, tendremos 80 casos de prueba (10*8)
* **N-Wise:**
          * Consiste en considerar todas las combinaciones posibles de valores entre las variables, multiplicando los números totales de valores de cada variable
          * Este enfoque genera el mayor número de casos de prueba debido a la multiplicación de todos los valores posibles
          * Por lo tanto, tendremos 115200 (8*10*5*3*4*8*3)

#### > CONJUNTOS DE CASOS DE PRUEBA

Vamos a obtener conjuntos de casos de prueba con las siguientes estrategias:
* **Each use:** Explicado en el apartado anterior, obteniendo, como máximo, 10 casos de prueba 
* **Pairwise:** Explicado en el apartado anterior, obteniendo, como máximo, 80 casos de prueba
* **Cobertura de decisiones:** Consiste en evaluar cada decisión a valores true/false, cumpliéndose dicha cobertura cuando cada decisión se evalúe al menos una vez. En nuestro caso, cada decisión será una sentencia if else del pseudo, obteniéndose 5 casos de prueba
* **Cobertura modificada de condiciones y decisiones (MC/DC):** Consiste en evaluar una condición y una decisión, ambas globales, a valores true/false, cumpliéndose dicha cobertura cuando cada posible valor de la condición global determina la salida de la decisión global tantas veces como el mínimo número de casos de prueba que se pueden obtener. En nuestro caso, esta premisa ha de cumplirse, al menos, 3 veces

#### > EACH USE 

<img width="1044" height="221" alt="image" src="https://github.com/user-attachments/assets/e672d468-21c1-44bc-a642-d6d0af1753b2" />

#### > PAIRWISE 

Debido a que son muchos casos de prueba para esta estrategia, vamos a mostrar los primeros 20 casos de prueba

<img width="950" height="444" alt="image" src="https://github.com/user-attachments/assets/660d4438-992e-4296-82b5-ac05a8d755c7" />

#### > COBERTURA DE DECISIONES

<img width="659" height="134" alt="image" src="https://github.com/user-attachments/assets/0a39befc-6745-474a-962b-4b4a622f6a2b" />
<img width="886" height="121" alt="image" src="https://github.com/user-attachments/assets/7e34c0bc-551b-4f7d-9db8-91782bb7eeac" />
<img width="886" height="108" alt="image" src="https://github.com/user-attachments/assets/7d58032c-3ad8-4730-8ff0-077a94c07d14" />
<img width="1046" height="317" alt="image" src="https://github.com/user-attachments/assets/434cc355-df24-4240-b494-8f1e6474c171" />
<img width="886" height="347" alt="image" src="https://github.com/user-attachments/assets/9250bd5b-411a-48a3-ab6c-57ab29e2f9e8" />
<img width="1038" height="296" alt="image" src="https://github.com/user-attachments/assets/3f5a128e-b20a-4343-abfb-42c49439cff6" />
<img width="886" height="247" alt="image" src="https://github.com/user-attachments/assets/7814e042-1069-440d-907e-57499be64eb8" />
<img width="1092" height="437" alt="image" src="https://github.com/user-attachments/assets/80fb52e8-a169-4502-9e9e-101f4173d04e" />
<img width="1089" height="267" alt="image" src="https://github.com/user-attachments/assets/7a8ff5f3-2661-40c5-a7f4-8f087058dc91" />
<img width="1050" height="441" alt="image" src="https://github.com/user-attachments/assets/27926a73-988b-4128-9b88-442a84b6ef89" />

#### > COBERTURA MC/DC

<img width="886" height="194" alt="image" src="https://github.com/user-attachments/assets/8cdd4184-69e8-433b-adfb-21bc7fb86f37" />

Las condiciones dominantes equivalen a las sentencias if else 1, 2 y 5

#### > OBSERVACIONES

* **Combinatoria total (N-wise):** 46080 casos
Este método genera todas las combinaciones posibles de los valores de las variables. Esta cobertura es completa ya que asegura que todas las combinaciones son probadas y detecta cualquier error relacionado con interacciones entre variables. Sin embargo, el número de casos puede ser muy alto, lo que incrementa el tiempo y costo de las pruebas
* **Each-use: 10 casos**
Este enfoque selecciona un conjunto reducido de pruebas en el que cada valor de cada variable se utiliza al menos una vez. Esto garantiza que todas las clases de equivalencia y límites se prueben. La cobertura es parcial, ya que no considera combinaciones entre valores de diferentes variables, pero es suficiente para validar individualmente cada valor y reducir la cantidad de pruebas
* **Pairwise: 82 casos**
Este método combina pares de valores de las variables, asegurando que cada par de valores sea probado al menos una vez. Se enfoca en detectar errores en interacciones entre dos variables. La cobertura es moderada, ya que asegura que los errores que dependen de interacciones entre pares de variables sean detectados, pero no cubre interacciones complejas entre tres o más variables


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

Realizado por: Manuel Porrero Sierra y David Ruiz Sánchez

### **Implementación de las pruebas**

#### > UNIDADES DE PRUEBA

* Clase Principal: Recomendacion
* Método a probar: getRecomendacion
* Clases objeto:
      * Instalaciones.java
      * Usuario.java
      * Clima.java

#### > VARIABLES A TENER EN CUENTA

* **usuario.isSintomas() (Booleano):** Indica si el usuario presenta síntomas de enfermedad.
* **usuario.isPlenas_facultades() (Booleano):** Indica si el usuario está en buen estado físico.
* **clima.getTemperatura() (Número Entero):** Temperatura actual.
* **clima.getHumedad() (Número Entero):** Porcentaje de humedad relativa.
* **clima.isPrec_agua() (Booleano):** Indica si hay precipitación de lluvia.
* **clima.isPrec_nieve() (Booleano):** Indica si hay precipitación de nieve.
* **clima.isNublado() (Booleano):** Indica si el cielo está nublado.
* **instalaciones.isAforo() (Booleano):** Indica si el aforo está superado (true = lleno, false = hay sitio).

#### > VALORES DE PRUEBA

* **Variable: clima.getTemperatura()**
El código usa < y >. Esto genera casos de prueba críticos.                              
        * **Clases de Equivalencia (CE):**                                                                                 
        	* T < 0 (Invierno/Esquí)                       
           	* 0 < T < 15 (Senderismo)                    
                * 15 < T < 25 (Catálogo general)                          
                * 25 < T < 35 (Cultural - Este rango oculta al de playa entre los valores 30 y 35)                     
                * T > 30 (Playa - Solo accesible si T >= 35 debido al condicional anterior)                           
        * **Valores Límite (VL):**                               
                * Para 0: -1, 0, 1 (El valor 0 provocará error).                               
                * Para 15: 14, 15, 16 (El valor 15 provocará error).                            
                * Para 25: 24, 25, 26 (El valor 25 provocará error).                                
                * Para 30 y 35: 30, 31, 34, 35, 36.                                    
        * **Conjetura de Errores:**                                                                         
                *Los valores que no entran dentro de ningún rango (0, 15, 25) devolverán "" (cadena vacía).                         
* **Variable: clima.getHumedad()**                                                                
        * **Clases de Equivalencia (CE):**                                    
                * H < 15 (Condición para esquí/casa).                              
        	* H < 60 (Condición para catálogo general).                                                 
	        * 15 <= H <= 60 (Valores que no activan ninguna condición).                                
        * **Valores Límite (VL):**                                
                * Para 15: 14,15,16                             
                * Para 60: 59,60,61                            
* **Variables Booleanas de Clima (isPrec_agua, isPrec_nieve, isNublado)**                                                                             
        * **Clases de Equivalencia (CE):**                                                              
                * true, false (Para cada una de las variables).                                           
        * **Conjetura de Errores (Err):**                                                          
                * Lluvia y Nieve a la vez: isPrec_agua()=true AND isPrec_nieve()=true.                                          
* **Variables Booleanas de Usuario (isSintomas, isPlenas_facultades)**                                                              
        * **Clases de Equivalencia (CE):**                                                                               
                * CE1 (Enfermo): isSintomas()=true OR isPlenas_facultades()=false.                                                                                          
                * CE2 (Sano): isSintomas()=false AND isPlenas_facultades()=true.                                         
* **Variable: instalaciones.isAforo()**                                                                             
        * **Clases de Equivalencia (CE):**                                                                                               
                * true (Aforo superado -> Error).                                                         
                * false (Aforo libre -> Disponible).                           


