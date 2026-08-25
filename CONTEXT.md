# Contexto del proyecto — Gestor Documental Maflow (nombre provisional)

Este documento es el punto de partida para arrancar el proyecto con Claude Code. Resume el problema, el sistema legado que se va a reemplazar, las decisiones ya tomadas y el modelo propuesto para el MVP. Está escrito para que un agente (o una persona nueva en el proyecto) pueda entender el "por qué" sin haber visto la conversación original.

## 1. Objetivo del proyecto

Maflow (proveedor de automoción, member of Boryszew Group) tiene un gestor documental interno muy antiguo que organiza toda la documentación de planta (instrucciones de trabajo, especificaciones, planes de vigilancia, etc.) por Línea de producción → Pieza → Fase del proceso. Se quiere **reemplazarlo por un sistema nuevo**, más escalable, y en la medida de lo posible **basado en datos estructurados en vez de en archivos estáticos** (PDFs/imágenes), de forma que un dato que se repite en varios documentos (p. ej. un parámetro de corte) se edite una sola vez y se propague a todos los sitios donde se usa.

Es un proyecto bastante más ambicioso que un helpdesk típico: no es solo CRUD de tickets, es modelar la estructura de producción de una planta industrial (líneas, piezas, fases, especificaciones) y la gestión documental controlada que exige el sector automoción.

## 2. Análisis del sistema legado

Se analizaron capturas de pantalla del sistema actual ("Gestor Documental MAFLOW", versión 6.15). Así es como funciona:

### 2.1 Parte pública (visor, sin login aparente)

Árbol de navegación fijo, en este orden:

1. **Línea de producción** — pantalla inicial con ~24 botones: BORYGO, CORTE, FAB. ADITIVA 3D, L. HIDROALCOHOL, LEF, Línea PD/PL/PS/RACORES/SEG, LOG. RECEPCIÓN, LOG. EXPEDICIONES, NISSAN/RENAULT, PRL: FICHAS LOTO / FICHAS SEG. / PREVENCIÓN, RECAMBIOS B9/CLIMA/GP418/PSPLPD/PSPQ26, REFRIG. MÓVIL. Además hay una sección aparte de "Documentos Corporativos" que no cuelga de ninguna línea.
2. **Pieza** — al entrar en una línea, se elige una pieza de un desplegable o de una lista de botones (identificadas por referencia, ej. `9744011075244AS`). Antes de elegir pieza también se muestran los **"documentos generales de la línea"** (aplican a toda la línea, no a una pieza concreta): estándares 5S, hojas de trabajo estándar por módulo, modo operativo, matriz de referencias, kanban, etc.
3. **Fase** — al elegir una pieza se abre su hoja de ruta: un diagrama de flujo (PDF) con las fases del proceso (Corte, Brida/Junta, Engaste, Test Estanqueidad, Aceitado/Taponado/Etiqueta, Embalaje...), cada una como un botón lateral.
4. **Documentos de la fase** — al elegir una fase se listan los documentos específicos de esa combinación línea+pieza+fase: Modo Operativo (MO), Plan de Vigilancia (PV) ligado a un número de operación, Especificaciones de Producción (SPP), Especificaciones de Proceso (SP). Los documentos en **rojo son de "obligada apertura"**, el resto (amarillo) son de consulta.
5. Algunos documentos (ej. `SPP-006` parámetros de corte) contienen tablas grandes donde cada fila referencia un código de material (ej. `H09A290100900`) que a su vez es un enlace a otro documento — es decir, el propio PDF actúa como índice de otros documentos, todo montado a mano.

### 2.2 Parte privada (backoffice)

- **Gestor Documental**: CRUD de todos los documentos. Cada "Ficha de Documento" tiene: Referencia, Descripción, Categoría de Documento (ej. "Documentos Línea"), Tipo de Documento (ej. MO, SPP ESPECIFICACIÓN PRODUCTO, SP ESPECIFICACIÓN PROCESO CALIDAD, MEJORA CONTINUA, DOCUMENTACIÓN MÉTODOS, DOCUMENTOS GENERALES), Departamento (ej. MÉTODOS Y TIEMPOS), y flags: Multimedia, Obsoleto, Destacado, Publicado (solo lo publicado aparece en el visor público). Tiene una pestaña "Panel versiones" — así que sí llevan histórico de versiones por documento.
- **Hojas de Ruta**: módulo separado que asocia Línea + Pieza → un documento (la hoja de ruta/diagrama de flujo de esa pieza). Es una tabla plana con filtros por Línea y Pieza.
- Hay un menú "Ficheros Maestros" (catálogos) cuyo contenido no se llegó a inspeccionar en detalle — probablemente ahí es donde se configuran categorías, tipos, departamentos, y posiblemente la relación fase↔documento, aunque esto último no está confirmado.

### 2.3 El problema real

Todo el sistema es una capa de metadatos alrededor de **archivos estáticos**. La jerarquía Línea→Pieza→Fase decide *dónde se muestra* un documento, pero el *contenido* (parámetros, cotas, códigos de referencia) vive dentro del PDF/imagen, no en base de datos. Si un parámetro de corte cambia y aparece en 3 documentos distintos, hay que editar los 3 archivos a mano — no hay una única fuente de verdad, ni forma de saber automáticamente qué otros documentos quedan desactualizados.

## 3. Decisiones ya tomadas (con el usuario, Diego)

- **Stack**: Node.js (Express o NestJS, a decidir en fase de scaffolding) + PostgreSQL + Prisma como ORM + React en frontend. Mismo tipo de stack que usó en su proyecto anterior (helpdesk).
- **Alcance del MVP**: **no** empezar directamente por el catálogo de datos compartidos (lo más ambicioso). Empezar por una **réplica relacional completa** del árbol actual (Línea → Pieza → Fase → Documentos) sobre un esquema de base de datos limpio, con versionado y flujo de publicación — sustituyendo la lógica ad-hoc del sistema viejo por una tabla de asignación reutilizable. Esto ya destraba la reutilización de un mismo documento en varios sitios sin duplicar el archivo.
- **Alcance geográfico**: solo la planta de Maflow por ahora. No se necesita diseño multi-planta/multi-tenant para Boryszew Group todavía, pero conviene no cerrar la puerta del todo (ver modelo de datos).
- **Postura sobre "todo en base de datos"**: es una buena dirección pero no 100% realista ni deseable de golpe. En automoción (IATF 16949) los documentos de calidad controlados (Planes de Vigilancia, Modos Operativos...) necesitan versión, aprobación y trazabilidad de lectura — no basta con un valor suelto en una tabla. La estrategia correcta es separar:
  - **Datos atómicos** (parámetros de corte, referencias de material, cotas) → deben vivir en BD como registros reutilizables, no repetidos dentro de cada PDF.
  - **Documentos controlados** (instrucciones, planes de vigilancia) → siguen siendo documentos versionados/aprobados, pero cuando sea posible se componen a partir de esos datos atómicos, y el sistema debe avisar qué documentos quedan "por revisar" cuando cambia un dato del que dependen.
  - Esta separación es la Fase 1+, no el MVP.

## 4. Modelo de datos propuesto para el MVP (Fase 0)

```mermaid
erDiagram
    LINEA ||--o{ PIEZA : "tiene"
    PIEZA ||--o{ FASE : "tiene"
    DOCUMENTO ||--o{ VERSION_DOCUMENTO : "tiene versiones"
    DOCUMENTO ||--o{ ASIGNACION_DOCUMENTO : "se asigna a"
    LINEA ||--o{ ASIGNACION_DOCUMENTO : "ámbito posible"
    PIEZA ||--o{ ASIGNACION_DOCUMENTO : "ámbito posible"
    FASE ||--o{ ASIGNACION_DOCUMENTO : "ámbito posible"
    CATEGORIA_DOCUMENTO ||--o{ DOCUMENTO : "clasifica"
    TIPO_DOCUMENTO ||--o{ DOCUMENTO : "clasifica"
    DEPARTAMENTO ||--o{ DOCUMENTO : "clasifica"
    USUARIO ||--o{ VERSION_DOCUMENTO : "autor de"
```

`ASIGNACION_DOCUMENTO` es la pieza clave del nuevo diseño: es una tabla puente polimórfica (`documento_id`, `tipo_ambito` ENUM('linea','pieza','fase'), `ambito_id`) que sustituye la lógica difusa del sistema actual. Con esto, un mismo documento (ej. "Marcas Nominativas BP") puede colgar de una línea entera, de varias piezas y de fases distintas, sin duplicar el archivo ni la ficha.

### Tablas / entidades

| Entidad | Campos clave | Notas |
|---|---|---|
| `linea` | id, nombre, orden, activa | Línea de producción (CORTE, RECAMBIOS CLIMA...) |
| `pieza` | id, linea_id, referencia_interna, referencia_cliente, cliente, nombre | Cliente ej. Renault/Nissan |
| `fase` | id, pieza_id, nombre, num_operacion, orden | Paso de la ruta (Corte, Engaste, Test...) |
| `documento` | id, referencia, descripcion, categoria_id, tipo_id, departamento_id, obligatorio, destacado, publicado, obsoleto | Ficha de metadatos, sin el archivo en sí |
| `version_documento` | id, documento_id, num_version, archivo_url, fecha_edicion, autor_id, changelog | Histórico — sustituye al "Panel versiones" actual |
| `asignacion_documento` | id, documento_id, tipo_ambito, ambito_id | Tabla puente polimórfica: dónde aparece cada documento |
| `categoria_documento`, `tipo_documento`, `departamento` | id, nombre | Catálogos maestros (hoy son dropdowns fijos) |
| `usuario`, `rol` | — | Quién edita/publica en el backoffice |

Para dejar la puerta abierta a multi-planta sin sobre-diseñar ahora: se puede añadir una columna `planta_id` a `linea` desde el principio (con una única planta "Maflow" precargada) en vez de añadir una tabla `planta` completa — así el MVP no se complica pero el día de mañana no hay que remodelar la clave foránea.

## 5. Roadmap por fases

1. **Fase 0 (MVP)** — Réplica relacional del sistema actual:
   - Visor público: navegación Línea → Pieza → Fase → Documentos, igual que hoy, más buscador transversal (por referencia/tipo/línea) que hoy no existe.
   - Backoffice: CRUD de documentos con subida de archivo, versionado con histórico, flags (publicado/destacado/obsoleto/obligatorio), gestión de catálogos maestros (categoría/tipo/departamento).
   - "Documentos generales de línea/fase" se resuelven con el mismo mecanismo de `asignacion_documento`, sin tablas especiales aparte.
   - Visor de documentos embebido (PDF/imágenes).
2. **Fase 1** — Catálogo de datos compartidos: mover los datos más duplicados (candidatos claros: parámetros de corte tipo `SPP-006`, catálogo de referencias de material tipo `H09A290100900`) a tablas propias (`parametro`, `referencia_material`), renderizadas dinámicamente en vez de vivir pegadas en un PDF.
3. **Fase 2** — Dependencias y alertas: cuando cambia un dato atómico, marcar automáticamente los documentos que lo usan como "pendiente de revisión/republicación".
4. **Fase 3** — Extras: QR en puesto de trabajo → línea/pieza/fase directamente, registro de quién ha abierto los documentos de "obligada apertura" (trazabilidad de formación/PRL), generación de PDF "congelado" para auditoría a partir de datos vivos, posible integración con los módulos ya existentes de Gestión de Cursos / GMAO / PRL.

## 6. Preguntas abiertas (a resolver antes o durante el arranque)

- **Autenticación**: ¿el visor público se mantiene sin login (como hoy, accesible por enlace) y solo el backoffice requiere login? ¿O se quiere añadir algún control de acceso en el nuevo sistema?
- **Almacenamiento de archivos**: disco local, S3/MinIO u otro. Afecta al campo `archivo_url` de `version_documento`.
- **Volumetría aproximada**: número de líneas, piezas y documentos actuales, para dimensionar (búsqueda, paginación, etc.). No se ha confirmado con el sistema legado más allá de lo visible en las capturas.
- **Departamentos/categorías/tipos reales**: en las capturas se ven ejemplos (MO, SPP, SP, Mejora Continua...) pero conviene volcar el listado completo desde el sistema actual antes de fijar el catálogo maestro definitivo.
- **Migración de datos**: ¿hay forma de exportar el contenido actual (documentos + metadatos) del sistema legado, o habrá que re-subir todo a mano?
- **Framework backend definitivo**: Express (más simple, más control) vs NestJS (más estructura/convención, mejor para un proyecto que va a crecer en complejidad como este). Recomendación: NestJS, dado que el modelo de datos y las reglas de negocio (versionado, asignaciones, futuras dependencias) van a crecer bastante.

## 7. Cómo arrancar (sugerido para Claude Code)

1. Confirmar/ajustar el esquema de la sección 4 con Diego si hace falta.
2. Montar el monorepo (o dos repos: `api/` y `web/`) con Node.js + TypeScript.
3. Definir el schema de Prisma a partir de la tabla de la sección 4 y generar la migración inicial contra PostgreSQL.
4. Sembrar datos de ejemplo (seed) con 2-3 líneas, unas pocas piezas y fases, y un puñado de documentos, replicando el caso real de "RECAMBIOS CLIMA" visto en las capturas, para poder probar la navegación completa desde el primer commit.
5. Backend: API REST (o GraphQL si se prefiere) cubriendo el árbol de navegación pública y el CRUD del backoffice.
6. Frontend: vista pública (árbol de navegación + visor de documento) y vista privada (backoffice con tablas y formularios), reutilizando componentes.
7. Dejar Fase 1 (datos compartidos) fuera del código inicial, pero con el modelo de la sección 4 ya pensado para no tener que romper el esquema al añadirla.
