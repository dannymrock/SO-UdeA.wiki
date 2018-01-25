# Introduccion al lenguaje C

> **Objetivos**
> * Conocer las generalidades del lenguaje de programación C.
> * Conocer la estructura de un programa en C.
> * Introducir el uso de las funciones y establecer cómo se realiza el paso de parámetros a funciones.


```C
/* Librerias */
#include <libreriaSistema>
#include "libreriaUsuario"

/* Macros y define*/
#define CTE VALOR_CTE

/* Variables globales*/
tipo varG1, varG2, ...;

int main(int argc, char *argv[]) {
  /* Variables locales */
  tipo varL1, varL2, ...;
  /* Instrucciones */
  ...
  codigo
  ...
  return 0;
}
```
Lenguaje java --> https://goo.gl/kKWUEg

```java
public class Hello {
    public static void main(String[] args) {
      System.out.println("Hello world");
    }
}
```

Lenguaje C --> https://goo.gl/9CKdbC

```C
#include <stdio.h>

int main(int argc, char *argv[])
{
  printf("%s","Hello, World");
  return 0;
}

```

https://www.geeksforgeeks.org/data-types-in-c/




| Tipo de dato                                | Tamaño (en bytes) | Rango                     | Especificador de formato |
|---------------------------------------------|-------------------|---------------------------|--------------------------|
| short (short int)                           | 2                 | -32768 to 32767           | %hd                      |
| unsigned short (unsigned short int)         | 2                 | 0 to 65535                | %hu                      |
| unsigned (unsigned int)                     | 4                 | 0 to 4294967295           | %u                       |
| int                                         | 4                 | 2147483648 to 2147483647  | %d                       |
| long (long int)                             | 4                 | 2147483648 to 2147483647  | %ld                      |
| unsigned long (unsigned long int)           | 4                 | 0 to 4294967295           | %lu                      |
| long long (long long int)                   | 8                 | -(2^63) to (2^63)-1       | %lld                     |
| unsigned long long (unsigned long long int) | 8                 | 0 to 18446744073709551615 | %llu                     |
| char (signed char)                          | 1                 | -128 to 127               | %c                       |
| unsigned char                               | 1                 | 0 to 255                  | %c                       |
| float                                       | 4                 |                           | %f                       |
| double                                      | 8                 |                           | %lf                      |
| long double                                 | 12                |                           | %Lf                      |


| Caracter de escape                               | Singnificado | Codigo ASCII                     |
|---------------------------------------------|-------------------|---------------------------|
| \a                          | Caracter de alerta (timbre)                | 7           |
| \b                          | Retroceso de espacio                | 8           |
| \f                         | Avance de pagina               | 12           |
| \n                          | Nueva linea                | 10           |
| \r                          | Retorno de carro                | 13           |
| \t                          | Tabulacion horizontal                | 9           |
| \v                          | Tabulacion vertical                | 11           |
| \\                          | Backslash ( \ ).              | 92           |
| \?                          | Interrogacion ( ? ).              | 63           |
| \'                          | Comilla sencilla ( ' ).              | 39           |
| \"                          | Comillas dobles.              | 34           |
| \0nn                          | Numero octal.              |            |
| \Xnn                          | Numero hexadecimal              |            |
| \0                          | Caracter nulo o terminacion de cadena              |           |










