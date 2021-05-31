# Comentarios en Java de una sola línea
Comienzan por un doble `slash` `"//"`, al colocar el doble `slash` en cualquier línea de código, todo lo que haya de ahí en adelante en dicha línea será tomado como comentario, ten en cuenta que el doble `slash` solo convierte en comentario al texto que pertenezca a su misma línea, las líneas de abajo de este, no se verán afectadas


# Comentarios en Java de múltiples líneas
Estos comentarios van cerrados entre `"/*"` y `"*/"`, es decir comienzan donde se ponga `"/*"` y terminan donde esté el `"*/"`, siendo esto una manera mucho más sencilla en vez de esta añadiendo doble slash `"//"` a cada línea. A diferencia de los comentarios de una sola línea, al poner el símbolo `"/*"` todo el código que haya tanto en la misma línea, como en las línea posteriores de este se convertirán en comentarios hasta que pongamos el `"*/"` para indicar que hemos cerrado los comentarios


# Comentarios de documentación en Java (Javadoc):
Son de especial utilidad al momento de documentar no sólo el código fuente, sino el proyecto como tal. Estos comentarios van cerrados entre `"/**"` y `"*/"`, es decir comienzan donde se ponga `"/**"` y terminan donde esté el `"*/"`.Cabe resaltar que estos comentarios a diferencia de los comentarios de múltiples líneas, inician con `"/**"` (doble asterisco) en lugar de `"/*"` (un solo asterisco). Adicionalmente, se recomienda que cada línea que compone el bloque de comentarios inicie con `"*"`.

Estos comentarios además requieren de algunos "componentes" para indicar los componentes del código fuente, tales como parámetros, tipos de retorno, entre otros. Estos "componentes" se normalmente se preceden por un `@`, por ejemplo para indicar un parámetro de una función de usa `@param`, o para indicar detalles sobre el retorno se usa `@return`.