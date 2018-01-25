# Introduccion al lenguaje C

> **Objetivos**
> * Conocer las generalidades del lenguaje de programación C.
> * Conocer la estructura de un programa en C.
> * Introducir el uso de las funciones y establecer cómo se realiza el paso de parámetros a funciones.

## 1. Formato tipico de un programa en C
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
A modo de repaso, los comandos se muestran los comandos empleados para compilar y correr el programa en C:
```
[user@cluster test4]$ gcc -Wall hello.c -o hello.out
[user@cluster test4]$ ls
hello.c  hello.out
[user@cluster test4]$ ./hello.out
Hello, World
```
## 2. Tipos de Datos
Los tipos de datos básicos incorporados en C son enteros, reales y carácter. En la siguiente tabla se resumen estos:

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

El manejo con este tipo de datos es muy similar al que se hace en java. Cabe resaltar que de los tipos de datos enteros, el tipo **char** se utiliza para representar caracteres de modo que las constantes tipo **char** pueden ser:
1. Pueden ser caracteres encerrados entre comillas ('A', 'b', 'p') asociados a un valor ascii.
2. Caracteres no imprimibles (tabulación, avance de página) los cuales se representan con secuencias de escape ('\n', '\t'). La siguiente tabla muestra algunos de estos:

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

3. Variables 
Una declaración indica el tipo de variable y le sirve al compilador para determinar la cantidad de memoria requerida para almacenar la variable deseada. El formato básico para declarar una variable es:
```C
tipo var1, var2, ...;
```
Si la declaración produce también un almacenamiento (inicializacion), entonces es una definición.
```C
tipo var = valor inicial;
```
**Nota**: Todas las variables en C se declaran o definen antes de ser utilizadas, de lo contrario el compilador arrojara error.

#### Ejemplo:
A continuacion se muestran varias declaraciones de variables, note que la forma es similar a la empleada en java:
```C
int i, j, k;
float length, height;
char midinit;
float total = 16.78;
int a = 1, b = 2;
char ac = '@';
const IVA = 19
```
**Nota**: La palabra reservada **const** permite definir determinadas variables con valores constantes que no se pueden modificar.

4. Cadenas de caracteres
Una cadena de caracteres (C string) no es mas que un arreglo de caracteres (datos primitivos tipo char). Existen varias formas de declarar cadenas de caracteres:
1. Indicando el maximo numero de caracteres en la definición:
```C
char nombreCadena[TAM];
```
2. Inicializando la cadena de caracteres de modo que el compilador pueda deducir su tamaño:
```C
char nombreCadena[] = "Contenido_de_la_cadena";
```
3. Definiendo el tamaño e inicializando:
```C
char nombreCadena[TAM] = "Contenido_de_la_cadena";
```
El caracter NULL (\0) es colocado al final de la cadena para marcar el final de la cadena.

#### Ejemplo
1. Declarar una cadena llamada temp de 5 bytes cuyo contenido inicial sea *Hot*:

```C
char temp[5] = "Hot";
```
El resultado sera el siguiente:

| 'H' | 'o' | 't' | '\0' |   |
|-----|-----|-----|------|---|

Como punto a resaltar, el programador debe asegurarse que la cadena de caracteres sea lo bastante grande para el uso deseado. Vemos que **temp** mantiene hasta 4 caracteres mas el NULL (\0). 

2. Se tiene la siguientes declaraciones:
```C
char s1[6];
char s2[5] = "Hola";
char s3[] = "que mas\n\pues";
```
Responda las siguientes preguntas:
* ¿Cual es el tamaño de cada una de las cadenas?
* ¿Cual es el contenido almacenado en cada una?

Si lo ve necesario puede ayudarse del código que se encuentra en siguiente [pagina](https://goo.gl/R4rprK)

## 4. Sentencias de Control
Las Instrucciones de control en C son similares a las de Java.

## 5. Entrada y salida estándar

## 6. Funciones



es almacenado como un arreglo de caracteres

https://www.geeksforgeeks.org/data-types-in-c/






