# **_¿Qué es la documentación en Java?_**

>La documentación en un proyecto es una parte fundamental a futuro ya que cuando se programa una clase, se debe generar la documentación lo suficientemente detallada haciendo _**uso del Javadoc**_, con el fin de que otros programadores sean capaces de usarla sólo con su interfaz. No debe existir necesidad de leer o estudiar su implementación, lo mismo que nosotros para usar una clase del API Java no leemos ni estudiamos su código fuente.


[Documentación en Java] 
(https://javadesdecero.es/basico/tipos-comentarios-ejemplos/)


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


| Etiqueta    | Descripcion                                                                                                | Syntax                     |
|-------------|------------------------------------------------------------------------------------------------------------|----------------------------|               
| @author     | Agrega el autor de una clase.                                                                              | @author name-text          | 
| {@code}     | Muestra texto en fuente de código sin interpretar el texto como marcado HTML o etiquetas javadoc anidadas. | {@code text}               |
| {@docRoot}  | Representa la ruta relativa al directorio raíz del documento generado desde cualquier página generada.     | {@docRoot}                 |
| @deprecated | Agrega un comentario que indica que esta API ya no debe usarse.                                            | @deprecated deprecatedtext |
| @exception  | Agrega un subtítulo Throws a la documentación generada, con el nombre de la clase y el texto de descripción. | @exception class-name description | 
| {@inheritDoc} | Hereda un comentario de la clase heredable o interfaz implementable más cercana . | Inherits a comment from the immediate surperclass. |
| {@link}     | Inserta un enlace en línea con la etiqueta de texto visible que apunta a la documentación del paquete, la clase o el nombre de miembro especificados de una clase referenciada. | {@link package.class#member label} |
| {@linkplain} | Idéntico a {@link}, excepto que la etiqueta del vínculo se muestra en texto sin formato que en fuente de código. | {@linkplain package.class#member label} |
| @param      | Agrega un parámetro con el nombre de parámetro especificado seguido de la descripción especificada a la sección "Parámetros". | @param parameter-name description | 
| @return     | Agrega una sección "Devoluciones" con el texto de descripción.                                             | @return description        |
| @see        | Agrega un encabezado "Ver también" con un enlace o entrada de texto que apunta a una referencia.           | @see reference             |
| @serial     | Se utiliza en el comentario del documento para un campo serializable predeterminado.                       | @serial field-description | include | exclude |
| @serialData | Documenta los datos escritos por los métodos writeObject () o writeExternal ().                            | @serialData data-description | 
| @serialField| Documenta un componente ObjectStreamField.                                                                 | 	@serialField field-name field-type field-description |
| @since      | Agrega un encabezado "Desde" con el texto desde especificado a la documentación generada.                  | @since release             |
| @throws     | Las etiquetas @throws y @exception son sinónimos.                                                          |	@throws class-name description|
| {@value}    | Cuando se usa {@value} en el comentario de documento de un campo estático, muestra el valor de esa constante. | {@value package.class#field}| 
| @version    | Agrega un subtítulo "Versión" con el texto de la versión especificado a los documentos generados cuando se usa la opción -version. | @version version-text      |

## Estos comentarios con etiquetas de documentación pueden ir al inicio de:

- Una clase.
- Un atributo.
- Un método.

### Un ejemplo de etiquetas en comentarios:

| Ejemplo              |
|--------------------- |                                                                                                                                                                                                                                      
 /**
 *Esta clase contiene los atributos y métodos de un empleado
 *@author Mario Celis
 *@version 1.0 
 *@see Persona
 */

###

- Recordar que los comentarios javadoc son /** ... */. Se utiliza el carácter @ como anotación especial,
- para describir las etiquetas de documentación.
- Los comentarios se deben colocar justo antes del elemento a documentar.
- Se permite añadir elementos HTML a la documentación para enriquecer su presentación

