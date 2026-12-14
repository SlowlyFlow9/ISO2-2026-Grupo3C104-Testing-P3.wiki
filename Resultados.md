# Resultados de pruebas — Problema 3

Unidad probada: `Problema3.recomendarRiego`. La implementación de pruebas corresponde a Adrián y Aitana.

| Fecha | Commit | Tests | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|---|---|---|---|---|---|
| 2026-12-14 | rama `hotfix/casos-mcdc` | 295 | 0 | 0 | 100 % (15/15) | 100 % (28/28) |

## Casos ejecutados

| Conjunto | Casos |
|---|---|
| Each use | 19 |
| Pairwise | 247 |
| Decisiones, MC/DC y valores límite | 28 |
| Salida por defecto | 1 |

## Observaciones

- MC/DC: la condición `humedad >= 20` de Riego Ligero no se puede aislar por completo por el `if` anterior de Riego Intenso.
- Ningún test ha fallado.

## Cómo reproducirlo

`mvn clean verify site`

## Surefire

![Informe de Surefire](surefire.png)

## JaCoCo

![Informe de JaCoCo](jacoco.png)
