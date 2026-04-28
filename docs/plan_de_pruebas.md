# Plan de pruebas

## Estrategia
Se aplicarán pruebas funcionales manuales por consola con entradas fijas. Cada caso valida una funcionalidad específica del programa ARM64 y su salida esperada.

Supuesto mínimo:
- operandos cargados en registros o constantes definidas en código,
- salida legible en texto,
- compilación en entorno Linux con toolchain ARM64.

## Casos de prueba

| entrada | esperado | éxito |
|---|---|---|
| a=7, b=5, op=suma | salida: 12 | ✅ si imprime 12 |
| a=9, b=4, op=resta | salida: 5 | ✅ si imprime 5 |
| a=3, b=6, op=multiplicación | salida: 18 | ✅ si imprime 18 |
| a=0, b=8, op=suma | salida: 8 | ✅ si imprime 8 |
| a=5, b=5, op=resta | salida: 0 | ✅ si imprime 0 |

Criterio de aprobación sugerido:
- aprobar al menos 4 de 5 casos,
- sin fallas de compilación,
- macro obligatoria usada en ejecución real.
