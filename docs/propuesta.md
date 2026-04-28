# Propuesta de actividad

## Problema
Muchos estudiantes saben programar en alto nivel, pero no conectan ese conocimiento con el hardware real ni con el flujo profesional de colaboración en repositorios. Se requiere una actividad corta que aterrice registros, instrucciones y llamadas al sistema en ARM64.

## Justificación
La combinación de GitHub Classroom y micropráctica en ensamblador fortalece dos competencias clave:
1. Técnica: comprender cómo se ejecutan operaciones básicas a nivel de arquitectura.
2. Profesional: versionado, commits y trazabilidad de cambios.

## Alcance
Microproyecto individual con 3–5 funcionalidades pequeñas:
- suma,
- resta,
- multiplicación básica,
- despliegue del resultado.

Restricciones:
- núcleo obligatorio en ARM64 Assembly,
- al menos 1 macro,
- opcional mínimo en Bash para automatizar compilación,
- implementación sugerida ≤150 líneas.

## Arquitectura
Componentes propuestos:
- `src/main.S`: lógica principal en ARM64.
- `src/macros.inc` (opcional): macros reutilizables (`PRINT`, `LOAD_IMM`, etc.).
- `run.sh` (opcional): compila con `aarch64-linux-gnu-as` y enlaza con `ld`.
- `docs/`: evidencia y análisis.

Flujo:
1. Cargar operandos en registros.
2. Ejecutar macro/instrucciones de operación.
3. Preparar buffer de salida.
4. Invocar syscall de escritura.
5. Terminar con syscall de salida.

## Riesgos
- Entorno local sin toolchain ARM64.
- Confusión entre sintaxis GNU assembler y otras variantes.
- Errores silenciosos por manejo incorrecto de registros.

Mitigación:
- Proveer comandos de compilación exactos.
- Pedir pruebas incrementales por funcionalidad.
- Revisar con checklist de registros clobbered y convenciones básicas.
