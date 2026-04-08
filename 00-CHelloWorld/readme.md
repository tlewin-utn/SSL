Primero escribi el programa:

```c
#include <stdio.h>
int main(void){
    printf("Hello World\n");
    return 0;
}
```

Luego lo compile con:

```bash
gcc-15 -std=c23 hello.c -o hello
```

e hice ./hello para ver que este bien, lo mande a output.txt con:

```bash
./hello > output.txt
```

Borre el hello, e hice make hello
y luego make run para ejecutarlo

## Resultados

- **Compilador seleccionado:** `gcc-15` (GCC, instalación Homebrew).
- **Versión de ese compilador:** 15.2.0 — salida de `gcc-15 --version`: `gcc-15 (Homebrew GCC 15.2.0_1) 15.2.0`.
- **Versión de C que el compilador compila:** C23, invocada con `-std=c23`; el preprocesador define `__STDC_VERSION__` como `202311L` (estándar ISO C 2024 / C23).
