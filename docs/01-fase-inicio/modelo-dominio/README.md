[DocuMesh](../../README.md) / [Fase de Inicio](../README.md) / Modelo de Dominio

# Modelo de Dominio

## Propósito y alcance

Este es un **modelo conceptual**: identifica las entidades del dominio del negocio, sus atributos esenciales (los que un experto de negocio reconocería, no campos técnicos) y cómo se relacionan entre sí. Deliberadamente **no incluye métodos, visibilidad, ni patrones de diseño** — eso corresponde al Modelo de Diseño de la fase de Elaboración, derivado de los Casos de Uso mediante análisis de robustez.

Cada clase de este modelo debe poder trazarse a un término del Glosario (pendiente de crear).

## Diagramas

- [Diagrama de Clases](diagrama-clases.md) — entidades del dominio y cómo se relacionan. Incluye sus decisiones de modelado.
- [Diagrama de Estados de VersionDocumento](diagrama-estados.md) — ciclo de vida de la aprobación de una versión de documento. Incluye sus decisiones de modelado.

## Pendiente para Elaboración

Este modelo se usará como insumo, no como resultado final. En Elaboración, cada caso de uso arquitectónicamente significativo pasará por análisis de robustez y podrá:

- Añadir atributos técnicos y métodos a estas clases (pasan a ser clases de diseño).
- Traducir la restricción `{xor}` de `AsignacionDocumento` a su implementación relacional concreta (columna `tipo_ambito` ENUM + `ambito_id`, según ya se esbozó en [CONTEXT.md](../../../CONTEXT.md)).
- Fijar cómo se implementa `planta_id` en `Linea` (preparación multi-planta, ya comprometida como restricción en Documento de Visión §6) — no se modela aquí porque hoy solo existe una planta (Maflow) y es un detalle de esquema relacional, no un concepto de dominio.
- Confirmar si `autor` y `aprobador` de `VersionDocumento` necesitan restricción de permisos distinta entre `Editor` y `Administrador`, o si ambos roles siguen siendo intercambiables como hoy se ha decidido.
