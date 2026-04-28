# Actividad: GitHub Classroom + micropráctica de ARM64

## Objetivo
Diseñar y entregar una actividad corta para la materia de Arquitectura de Computadoras y Sistemas Embebidos donde el alumnado practique:
- flujo de trabajo en GitHub Classroom,
- lectura/escritura de ensamblador ARM64,
- verificación básica con pruebas manuales.

La micropráctica consiste en implementar una **calculadora mínima en ARM64 Assembly** con macros para operaciones simples y salida por consola.

## Instrucciones
1. Acepta la asignación en GitHub Classroom y clona tu repositorio.
2. Crea la carpeta `src/` con un archivo `main.S` (ARM64).
3. Implementa al menos 1 macro obligatoria (ejemplo: `PRINT`, `SUMA`, o `RESTA`).
4. Implementa de 3 a 5 funcionalidades pequeñas:
   - sumar dos enteros,
   - restar dos enteros,
   - multiplicar por sumas repetidas (sin librerías externas),
   - mostrar resultado por consola.
5. (Opcional mínimo) agrega un script Bash `run.sh` para compilar y ejecutar.
6. Mantén la solución total sugerida en **≤150 líneas** (sin contar comentarios extensos).
7. Documenta resultados en `docs/` y sube cambios con commits claros.

## Criterios
- Usa ARM64 Assembly como núcleo.
- Incluye al menos una macro funcional.
- No usar Python, Docker, Kubernetes, cloud adicional ni APIs pagadas.
- Sin frameworks pesados.
- Entrega documentación completa de esta actividad.

## Rúbrica breve
- **40% Implementación técnica**: ARM64 correcto, macro funcional, 3–5 funcionalidades.
- **25% Pruebas**: evidencia de ejecución y validación contra resultados esperados.
- **20% Estructura de repositorio**: orden, nombres, claridad.
- **15% Documentación**: propuesta, caso de uso, plan de pruebas y reflexión IA completas.
