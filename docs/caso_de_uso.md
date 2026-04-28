# Caso de uso: resolver operación aritmética básica en ARM64

## Actor
Estudiante de la materia de Arquitectura de Computadoras y Sistemas Embebidos.

## Flujo principal
1. El estudiante abre su repositorio de GitHub Classroom.
2. Escribe una macro en ARM64 para impresión o cálculo.
3. Implementa suma, resta y multiplicación simple.
4. Compila y ejecuta en terminal.
5. Verifica que la salida coincide con el resultado esperado.
6. Sube cambios y documentación final.

## Flujos alternos
### Alterno 1: no compila
1. El ensamblador marca error de sintaxis.
2. El estudiante corrige etiquetas, registros o directivas.
3. Reintenta compilación hasta obtener binario.

### Alterno 2: compila pero resultado incorrecto
1. La ejecución termina, pero el número mostrado es erróneo.
2. El estudiante depura registros intermedios y lógica de operación.
3. Ajusta macro/código y vuelve a probar.

## Criterios de aceptación
- Existe al menos una macro funcional en ARM64.
- Se implementan entre 3 y 5 funcionalidades pequeñas.
- La solución ejecuta y muestra resultados correctos en al menos 4 casos de prueba.
- La documentación en `docs/` está completa y coherente.
