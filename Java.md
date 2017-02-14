# Java Guía básica

## Compilación y ejecución de un archivo en java

1. La primera clase debe tener el nombre identico al del archivo.java que queramos compilar y debe ser publica.
2. dentro debe haver otra clase que puede ser:
  1. public o private segun el gusto.
  2. static: que no se puede cambiar sus funciones metodos variables más si modificar el contenido. También puede ser dynamic: que permite cambiar todo.
  3. void: que no retorna nada pero tambien puede reportar diferentes cosas como; cadenas de texto: String, enteros: int, decimales: float, entre otros, es posible devolver arreglos agregandole [] al objeto retornado.
  4. dentro de los corchetes de la clase "main" siempre debe ir los tipos de variables.

Para ejecutar el programa se necesita primero compilarlo usando el comando __javac__ seguido del nombre del archivo, en segunda instancia se vuelve a ejecutar solo el nombre del archivo con el comando __java__ antepuesto.

##  Variables de tipo cadena de texto

Las variables tipo texto se declaran anteponiendo la palabra String y seguido a eso el nombre de la variable: 
```
  String nombre_variable = "contenido de la variable entre comillas dobles";
```

### Algunos métodos utiles

**1. length():** Para saber el largo de un objeto, en este caso es la cantidad de caracteres.

**2. charAt(int):** Devuelve el caracter que se ubica en la posición dada por un numero entero.

**3. toLowerCase():** Devuelve la cadena de texto en minúsculas.

**4. toUpperCase():** Devuelve en mayusculas el texto.

**5. substring(int inicial, int final):** Sustrae la cadena de texto apartir del entero dado como posición inicial hasta el final.

**6. replace("caracter  o cadena a cambiar","nuevo caracter o cadena"):** Sustituye todos los caracter que esten a vambiar por el nuevo caracter.

**7. startsWith("caracter o cadena"):** Indica si la cadena empiza por ese caracter o subcadena (true) o no (false).

**8. endsWith("caracter o cadena"):** Indica si la cadena empiza por ese caracter o subcadena (true) o no (false).

**9. indexOf("caracter  o cadena",int_opcional):** Busca desde el principio de la cadena o desde la posicion del entero que se ponga como segundo parametro y devuelve la posicion o indice de este objeto.

**9. lastIndexOf("caracter o cadena",int_opcional):** Busca desde el final al inicio de la cadena o desde la posicion del entero que se ponga como segundo parametro y devuelve la posicion o indice de este objeto.

**10. equals("cadena a comparar"):** Compara la cadena de texto a quien se le aplica el metodo con la de denro del parentesis.

**11. equals-IgnoreCase("cadena a comparar"):** Compara la cadena de texto a quien se le aplica el metodo con la de denro del parentesis, ignorando las mayusculas y minúsculas.


##  Variables de tipo arreglo

Si se quiere tener un arreglo de cadenas de texto al lado del tipo de la variable se pone [] y se declara así:
```
  String[] arreglo = {"hola","Buenas tardes","Buenas noches"} ;
```
**Nota:** Si quieres imprimir un arreglo en la terminal debes importar la utilidad array así: __import java.util.Arrays;__.

**1. length:** Para saber el largo de un objeto, en este caso es la cantidad de elemtos en  el arreglo.