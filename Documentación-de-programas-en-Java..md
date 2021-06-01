# **_¿Qué es la documentación en Java?_**

>La documentación en un proyecto es una parte fundamental a futuro ya que cuando se programa una clase, se debe generar la documentación lo suficientemente detallada haciendo _**uso del Javadoc**_, con el fin de que otros programadores sean capaces de usarla sólo con su interfaz. No debe existir necesidad de leer o estudiar su implementación, lo mismo que nosotros para usar una clase del API Java no leemos ni estudiamos su código fuente.

## **_¿Qué es el Javadoc?_**
>Es una utilidad de Oracle que la mayoría de IDEs utilizan para la generación de comentarios y documentación de APIs en formato HTML a partir de código fuente Java.
• La herramienta Javadoc extrae esos comentarios especiales y genera páginas HTML para ser vistas desde el navegador. _De esta manera facilitamos poder navegar de una clase a otra_.

**La documentación de Java**

- Los diseñadores de Java definieron un método sencillo para generar la documentación de las clases y métodos:
- La documentación se inserta en el mismo fichero que el código (en forma de comentarios)



##### *Veamos en primer lugar qué se debe incluir al documentar una clase:*
a) Nombre de la clase, descripción general, número de versión y nombres de autores.

b) **Documentación de cada constructor o método** (especialmente los públicos) incluyendo: nombre del constructor o método, tipo de retorno, nombres y tipos de parámetros si los hay, descripción general, descripción de parámetros (si los hay)y descripción del valor que devuelve.

### ¿Qué hay que documentar?

|Hay que añadir explicaciones a todo lo que no es evidente.|
:--- |   
|No hay que repetir lo que se hace, sino explicar por qué se hace. |  

Y eso se traduce en algunos ejemplos como:

- ¿De qué se encarga una clase o un paquete?
- ¿Qué hace el método o constructor en caso que se utilice?
- ¿Cuál es el uso esperado del método?
- ¿Para qué se usa una variable?
- ¿Cuál es el uso esperado de una variable?
- ¿Qué algoritmo estamos usando, de dónde lo hemos sacado?
- ¿Qué limitaciones tiene el algoritmo y la implementación?
- ¿Qué se debería mejorar... si hubiera tiempo?


* Etiquetas de javadoc
La herramienta javadoc reconoce las siguientes etiquetas:


| Etiqueta    | Descripcion                                                                                                | Syntax                    |
|-------------|------------------------------------------------------------------------------------------------------------|---------------------------|               
| @author     | Agrega el autor de una clase.                                                                              | @author name-text         | 
| {@code}     | Muestra texto en fuente de código sin interpretar el texto como marcado HTML o etiquetas javadoc anidadas. | {@code text}              |
| {@docRoot}  | Representa la ruta relativa al directorio raíz del documento generado desde cualquier página generada.     | {@docRoot}                |
| @deprecated | Agrega un comentario que indica que esta API ya no debe usarse.                                            | @deprecated deprecatedtext|