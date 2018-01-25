# Introduccion al lenguaje C

> **Objetivos**
> * Conocer las generalidades del lenguaje de programación C.
> * Conocer la estructura de un programa en C.
> * Introducir el uso de las funciones y establecer cómo se realiza el paso de parámetros a funciones.

##1. Formato tipico de un programa en C
En su forma mas basica un programa en C tiene la siguiente estructura:

```C
/** Directivas del preprocesador */
// Librerias 
#include <libreriaSistema>
#include "libreriaUsuario"

// Macros y constantes con define
#define CTE VALOR_CTE

/* Variables globales*/
tipo1 varG1_1, varG2_1, ...;
tipo2 varG1_2, varG2_2, ...;
...

/* Funcion principal (Primera en ser llamada)*/
int main(int argc, char *argv[]) {
  /** Variables locales */
  tipo1 varL1_1, varL2_1, ...;
  tipo2 varL1_2, varL2_2, ...;
  ...
  /** Instrucciones */
  ...
  codigo
  ...
  return 0;
}
```
Como se puede notar, la forma es similar que la que se emplea en cualquier otro lenguaje. A continuacion se va a mostrar con un breve ejemplo un caso de aplicacion de la plantilla anterior.

#### Ejemplo:
Hacer un programa que despliegue **Hello world** en pantalla:
1. Empleando java
2. Empleando C

**Solucion**
1. **Empleando java**: a continuacion se muestra el codigo solucion en java:

```java
public class Hello {
    public static void main(String[] args) {
      System.out.println("Hello world");
    }
}
```
En [Solucion java](https://goo.gl/kKWUEg) se encuentra el codigo anterior online anteriormente mostrado

2. **Empleando C**: en el enlace [solucion en C](https://goo.gl/9CKdbC) esta el codigo C que implementa lo solicitado:
```C
#include <stdio.h>

int main(int argc, char *argv[])
{
  printf("%s","Hello, World");
  return 0;
}

```
##1. Tipos de Datos


Lenguaje java --> https://goo.gl/kKWUEg



Lenguaje C --> https://goo.gl/9CKdbC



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










