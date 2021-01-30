# PATRONES DE DISEÑO 
## Introducción
Los patrones de diseño son una solución general y reutilizable aplicable a diferentes problemas de diseño de software que **usan plantillas que identifican problemas en el sistema y proporciona soluciones apropiadas a problemas generales a los que se han enfrentado los desarrolladores durante un largo periodo de tiempo**, a través de prueba y error.

***

## ¿Por qué usar patrones de diseño?
Antes se requería completar todo el software antes de realizar pruebas, lo que suponía encontrarse con problemas. Para ahorrar tiempo y evitar volver a la etapa de desarrollo una vez que este ha finalizado, se introdujo una práctica de prueba durante la fase de desarrollo. 
Esta práctica se usa para identificar condiciones de error y problemas en el código que pueden no ser evidentes en ese momento.
Finalmente, los patrones de diseño **te ayudan a estar seguro de la validez de tu código, ya que son soluciones que funcionan y han sido probados por muchos desarrolladores** siendo menos propensos a errores.

***

## Tipos de patrones de diseño
### Patrones creacionales
Los patrones de creación proporcionan diversos mecanismos de creación de objetos, que aumentan la flexibilidad y la reutilización del código existente de una manera adecuada a la situación.
**Esto le da al programa más flexibilidad para decidir qué objetos deben crearse para un caso de uso dado.**

### Patrones estructurales
**Facilitan soluciones y estándares eficientes con respecto a las composiciones de clase y las estructuras de objetos.** El concepto de herencia se utiliza para componer interfaces y definir formas de componer objetos para obtener nuevas funcionalidades.

### Patrones de comportamiento
El patrón de comportamiento se ocupa de la comunicación entre objetos de clase. Se utilizan para detectar la presencia de patrones de comunicación ya presentes y pueden manipular estos patrones. **Estos patrones de diseño están específicamente relacionados con la comunicación entre objetos.**

***

# EJEMPLOS DE PATRONES DE DISEÑO
## Patrones Creacionales
### PROTOTYPE
Tiene como objetivo crear a partir de un modelo. Especificar el tipo de objetos que se crearán mediante una instancia prototípica, y crear nuevo objetos copiando este prototipo.

Tienen gran simplicidad ya que su concepto es de hacer una copia exacta de otro objeto, esto en lugar de crear uno nuevo, permite crear los objetos prediseñados sin la necesidad de conocer los detalles de la creación.

**¿Cuándo se utiliza Prototype?**

Cuando hablamos de la creación de objetos en los que podemos encontrar una manera óptima de instanciarlos, y es donde entra en juego la clonación. Si el costo de la creación de un nuevo objeto es grande y la creación es intensivo en recursos, clonamos el objeto.

El patrón de diseño Prototype funciona para esto, permite que un objeto pueda crear una copia de si mismo sin conocer su clase o ningún detalle sobre cómo crearlos.

**Aplicabilidad:**

* Utiliza el patrón Prototype cuando tu código no deba depender de las clases concretas de objetos que necesites copiar.
* Utiliza el patrón cuando quieras reducir la cantidad de subclases que solo se diferencian en la forma en que inicializan sus respectivos objetos. Puede ser que alguien haya creado estas subclases para poder crear objetos con una configuración específica.

**Implementación:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Fw0b16D/Implementacion-Prototype.png" alt="Implementacion-Prototype" border="0"></a>

El diagrama representa de forma básica la estructura de prototype, el cual se clasifica en 3 partes:

* **Client:** Es la clase encargada de solicitar al prototipo que realice la clonación necesaria.
* **Prototype:** Se declara una interfaz o clase abstracta en la cual definiremos la operación de clonado que será la utilizada para el proceso de clonación.
* **ConcretePrototypeN:** Implementa la Prototype y hace uso del método clone para realizar el clonado de la nueva clase deseada.

**Ejemplo:**
