<div align="center">

# 📈 GESTIÓN DE CALIDAD
</div>

***

## 3.1- FIABILIDAD
Para que sea fiable, el proyecto ha de:
- Tener mayor madurez, es decir, que el proyecto esté preparado para su uso. Para ello, nuestro sistema tiene que hacer correctamente las funciones tanto del cliente, como del servidor
- Tener disponibilidad, es decir, que el proyecto sea operativo siempre. Para ello, nuestro sistema puede tener varios servidores para que, si uno falla, otro pueda sustituirse en su lugar
- Tener tolerancia frente a fallos, es decir, que funcione correctamente, a pesar de tener fallos. Para ello, en nuestro proyecto se puede crear una captura de errores del sistema para que puedan ser arreglados
- Tener capacidad de recuperación, es decir, que pueda ser recuperado de forma sencilla cada vez que lo perdamos. Para ello, nuestro proyecto puede tener un control frente a pérdidas de datos o de partes del sistema, de tal forma que sean recuperados

Esta característica de calidad afecta a las siguientes fases de planificación de proyecto:
- Implementación, ya que hay que implementar el control de recuperación y las capturas de errores, lo que incrementa al menos 1 hora de tiempo en esta fase por caso de uso
- Pruebas, ya que hay que probar si el programa está operativo frente a fallos del servidor, y si el programa esta preparado para ser usado. Esta fase incrementara 1 hora de tiempo como máximo, para cada caso de uso

---

## 3.2- PORTABILIDAD
Para que sea portable, el proyecto ha de:
- Adaptarse al cliente que use este sistema. Para ello, hay que probar en distintos dispositivos el correcto funcionamiento del sistema
- Tener capacidad de ser instalado, de tal forma que el proyecto pueda instalarse en cualquier sistema operativo. Para ello, se pueden realizar pruebas de instalación del sistema en cada uno de los sistemas operativos   
- Tener capacidad de ser reemplazado, es decir, que el sistema pueda ser reemplazado cada vez que se mejore o se cambie en él. Para ello, habrá que implementar un sistema de cambios para que no haya errores al reemplazarse

Esta característica de calidad afecta a las siguientes fases de planificación de proyecto:
- Implementación, ya que hay que implementar un sistema de cambios para que pueda ser reemplazado correctamente, lo que incrementa 1 hora de tiempo en esta fase como máximo, por caso de uso
- Pruebas, ya que hay que probar si el programa puede ser usado por los clientes, y probar si es capaz de ser instalado en cada sistema operativo. Esta fase incrementara 2 horas de tiempo como máximo por caso de uso
