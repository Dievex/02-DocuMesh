[DocuMesh](../../README.md) / [Fase de Inicio](../README.md) / [Modelo de Dominio](README.md)

# Diagrama de Estados — Ciclo de vida de VersionDocumento

Complementa el [Diagrama de Clases](diagrama-clases.md): cómo cambia el atributo `estado` de una `VersionDocumento` a lo largo del tiempo.

<table>
<tr><td align="center">
<img src="../../puml/01-fase-inicio/modelo-dominio/diagrama-estados.svg" alt="Diagrama de Estados de VersionDocumento">
</td></tr>
<tr><td align="center"><i><a href="../../puml/01-fase-inicio/modelo-dominio/diagrama-estados.puml">Código fuente</a></i></td></tr>
</table>

## Decisiones de modelado (y por qué)

- **`Pendiente` es el único estado inicial, sin excepción.** Toda versión nueva —incluida una autoaprobada— pasa por `Pendiente` antes de resolverse; no existe un atajo de "subir ya aprobado". Esto mantiene un único camino de entrada al ciclo de vida y garantiza que siempre quede un evento de resolución (quién, cuándo) aunque el aprobador y el autor sean el mismo `Usuario`.
- **`Aprobado` y `Rechazado` son estados terminales.** Ninguno vuelve a `Pendiente`. Si una versión rechazada necesita corregirse, el `Editor`/`Administrador` sube una `VersionDocumento` nueva (nueva instancia, con su propio ciclo `Pendiente → ...`) en vez de reabrir la rechazada — mismo criterio que HelpDesk evitando estados "zombis" reutilizados en su Diagrama de Estados del Ticket. Mantiene además el historial íntegro: una versión rechazada sigue siendo consultable como lo que fue, sin mutarse en otra cosa.
- **El estado vive en `VersionDocumento`, no en `Documento`.** `Documento` no tiene ciclo de vida de aprobación propio — su única bandera de estado es `obsoleto`, ortogonal a esto (ver Diagrama de Clases). Es cada versión individual la que se aprueba o se rechaza.
- **No hay una transición explícita "elegir aprobador" separada de la creación.** El aprobador se fija en el mismo momento en que se sube la versión (Documento de Visión §3.2: "al subir una versión, el Editor elige un aprobador"), así que no hay un estado intermedio "sin aprobador asignado" que modelar — `Pendiente` ya implica que el aprobador está fijado y a la espera de resolver.
