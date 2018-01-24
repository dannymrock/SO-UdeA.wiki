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