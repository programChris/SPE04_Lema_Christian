# SPE04 - Comunicación entre Procesos con Memoria Compartida POSIX

**Asignatura:** Sistemas Operativos 
**Estudiante:** Christian Lema
**Fecha:** 21/1272026

## Descripción
Práctica en C que implementa comunicación entre dos procesos independientes mediante memoria compartida POSIX.
La coordinación entre ambos procesos se realiza mediante una bandera de estado definida en comun.h y pausas.

## Estructura del proyecto
* `comun.h`: Define el nombre del segmento, el tamaño del búfer y la estructura de datos compartidos.
* `emisor.c`: Solicita el mensaje por teclado, espera la respuesta (`estado == 2`), la imprime y elimina el segmento con `shm_unlink()`.
* `receptor.c`: Abre el segmento existente, espera el mensaje y realiza los cambios a mayusculas.

## Modificación realizada
En el bloque de procesamiento de `receptor.c` se implementó la inversión del texto recibido de atrás hacia adelante directamente sobre la memoria compartida:
* **Entrada:** `"hola linux"`
* **Salida:** `"xunil aloh"`

## Compilación
```bash
gcc -Wall -Wextra emisor.c -o emisor -lrt
gcc -Wall -Wextra receptor.c -o receptor -lrt
