# 00 - C Hello World

## Compilador

| Campo | Detalle |
|-------|---------|
| Compilador | GCC (GNU Compiler Collection) |
| Versión del compilador | GCC 13.2.0 (MinGW-w64) |
| Versión del lenguaje | C23 (también conocido como C2x) — `__STDC_VERSION__ = 202311L` |

> **Nota:** La versión del compilador (GCC 13.2.0) es distinta a la versión del lenguaje que compila (C23).  
> Una misma versión de GCC puede compilar múltiples versiones del estándar C (C11, C17, C23, etc.).

---

## Programa

Archivo: `hello.c`

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World! (C version: %ld)\n", __STDC_VERSION__);
    return 0;
}
```

---

## Compilación

```bash
gcc --version
gcc -std=c2x -o hello hello.c
```

## Ejecución

```bash
./hello
```

Salida esperada:
```
Hello, World! (C version: 202311)
```

## Redirección a archivo

```bash
./hello > output.txt
cat output.txt
```

---

## Makefile (crédito extra)

```makefile
CC = gcc
CFLAGS = -std=c2x -Wall

all: hello

hello: hello.c
	$(CC) $(CFLAGS) -o hello hello.c

run: hello
	./hello

output: hello
	./hello > output.txt

clean:
	rm -f hello hello.exe output.txt
```

Para compilar con make:
```bash
make
make run
make output
```
