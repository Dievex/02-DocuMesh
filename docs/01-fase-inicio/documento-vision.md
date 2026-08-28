[DocuMesh](../README.md) / [Fase de Inicio](README.md)

# Documento de Visión

---

## 1. Introducción

### 1.1 Propósito
Este documento recoge, valida y traza las necesidades y características de DocuMesh. Sirve de acuerdo entre los interesados sobre el problema a resolver y el alcance de la solución, y es el criterio contra el que se evalúa el éxito del producto.

### 1.2 Alcance
Aplica al producto DocuMesh como gestor documental de planta industrial: organización, publicación, versionado y consulta de la documentación técnica asociada a la estructura de producción (línea → pieza → fase del proceso). No cubre, en esta versión, la gestión de datos atómicos reutilizables (parámetros de proceso, referencias de material) como entidades propias de base de datos — esa capacidad es un objetivo de evolución explícito (ver §8) pero no del alcance inicial.

### 1.3 Modelo de despliegue
DocuMesh se despliega inicialmente **on-premise para una única planta**: Maflow (proveedor de automoción, miembro de Boryszew Group). El modelo de datos deja la puerta abierta a una futura extensión multi-planta dentro del grupo Boryszew, pero esa capacidad no se diseña ni se implementa en esta versión — se evita únicamente cerrar la puerta a nivel de esquema de datos.

---

## 2. Posicionamiento

### 2.1 Planteamiento del problema

| | |
|---|---|
| **El problema de** | la falta de una fuente única de verdad para la documentación técnica de planta (instrucciones de trabajo, especificaciones de proceso/producto, planes de vigilancia), hoy dispersa en archivos estáticos (PDF/imágenes) indexados a mano |
| **afecta a** | el departamento de Métodos y Tiempos (que mantiene y publica la documentación), Calidad (que exige control documental bajo IATF 16949) y los operarios/responsables de línea que la consultan a diario |
| **el impacto de lo cual es** | datos que se repiten en varios documentos (p. ej. un parámetro de corte) y hay que editar uno por uno a mano, sin garantía de consistencia entre ellos ni forma de saber qué documentos quedan desactualizados cuando cambia un dato; además, una estructura de navegación rígida y montada ad-hoc, sin buscador transversal |
| **una solución exitosa sería** | un gestor documental que reproduzca la navegación actual (línea → pieza → fase → documentos) sobre un modelo de datos limpio, con versionado, flujo de publicación y reutilización real de un mismo documento en varios ámbitos, más un camino claro de evolución hacia datos estructurados compartidos |

### 2.2 Planteamiento de posición del producto

| | |
|---|---|
| **Para** | Maflow y, por extensión, otras plantas de Boryszew Group |
| **Quienes** | necesitan organizar, versionar y publicar la documentación técnica de planta exigida por el sector automoción |
| **El** | producto DocuMesh |
| **Es** | un gestor documental industrial |
| **Que** | reemplaza el sistema legado replicando su árbol de navegación (línea → pieza → fase → documento) sobre un modelo de datos relacional limpio, con versionado, flujo de publicación y una tabla de asignación reutilizable que permite que un mismo documento cuelgue de varios ámbitos sin duplicar el archivo ni la ficha |
| **A diferencia de** | el sistema legado actual, que es una capa de metadatos ad-hoc sobre archivos estáticos, sin reutilización de datos, sin buscador transversal y sin trazabilidad automática de qué queda desactualizado |
| **Nuestro producto** | sienta las bases para evolucionar hacia datos atómicos reutilizables (parámetros de proceso, referencias de material) sin sacrificar el control de versión y aprobación que exige la documentación de calidad |

---

## 3. Descripción de los interesados y usuarios

### 3.1 Resumen de interesados (stakeholders)

| Nombre | Descripción | Responsabilidad |
|---|---|---|
| Product Owner | Dirige la visión y prioridades del producto | Aprobar alcance, prioridades y cada hito de fase |
| Maflow (organización adoptante) | Planta que opera la instancia | Define sus propias categorías, tipos de documento y departamentos dentro del producto |
| Departamento de Calidad | Define los requisitos de control documental exigidos por IATF 16949 | Validar que el flujo de versionado/publicación cumple los requisitos de trazabilidad |

### 3.2 Resumen de usuarios (roles dentro de la instancia)

| Nombre | Descripción | Representa a |
|---|---|---|
| Operario | Rol por defecto del visor público: solo lectura de documentación publicada, sin necesidad de iniciar sesión | Personal de planta en general (operarios, responsables de línea...) |
| Editor | Crea y mantiene fichas de documento, sube nuevas versiones de archivo; requiere sesión iniciada | Departamento de Métodos y Tiempos |
| Administrador | Gestiona catálogos maestros (categorías, tipos, departamentos) y la estructura línea/pieza/fase/operación; requiere sesión iniciada | TI o responsable funcional del sistema |

> El rol Operario es implícito: es el acceso por defecto al visor público, sin autenticación. Solo Editor y Administrador requieren inicio de sesión (backoffice).
>
> **Aprobador no es un rol propio**: es una capacidad que ejerce cualquier Editor o Administrador cuando se le asigna una solicitud de aprobación. A diferencia del sistema legado (donde publicar es un flag que activa el propio Editor sin control alguno), en DocuMesh toda nueva versión de un documento **debe ser aprobada** antes de ser visible al Operario — ver requisito obligatorio en §5. No se exige separación de funciones: quien sube una versión puede seleccionarse a sí mismo como aprobador.

### 3.3 Entorno de usuario
El visor público (rol Operario) se consulta desde navegador web estándar en planta, sin cliente de escritorio y sin login. El backoffice (roles Editor y Administrador) requiere autenticación. El detalle de infraestructura de despliegue (servidor, almacenamiento de archivos) se resuelve en la fase de Elaboración.

### 3.4 Necesidades clave de los interesados/usuarios

| Necesidad | Prioridad | Rol | Solución actual (legado) | Solución propuesta |
|---|---|---|---|---|
| Encontrar la documentación de una pieza/fase concreta | Alta | Operario | Navegación fija línea → pieza → fase | Misma navegación, sobre modelo de datos limpio |
| Buscar un documento sin conocer su ubicación exacta en el árbol | Alta | Operario | No existe | Buscador transversal por referencia/tipo/línea |
| Reutilizar un mismo documento en varias líneas/piezas/fases/operaciones sin duplicar el archivo | Alta | Editor | Lógica ad-hoc, poco fiable | Tabla de asignación polimórfica (`asignacion_documento`) |
| Mantener histórico de versiones de cada documento | Alta | Editor / Calidad | Existe ("Panel versiones") pero acoplado al sistema legado | Versionado explícito con autor y fecha |
| Publicar un documento solo cuando está listo y ha sido validado | Alta | Editor / Calidad | Flag "Publicado" sin ningún control — lo activa quien sube el documento | Flujo de aprobación obligatorio por versión (ver §5); solo la versión aprobada es visible al Operario |
| Marcar un documento como obsoleto sin borrarlo | Media | Editor | Flag "Obsoleto" | Mismo mecanismo |
| Imprimir una etiqueta de identificación de pieza en el momento de producción | Alta | Operario | Fuera del sistema documental (proceso ajeno, sin plantilla común gestionada aquí) | Formulario en el visor público (operario, pieza, utillaje, orden de producción, tipo de etiqueta, cantidad) que genera un PDF listo para imprimir |
| No tener que editar el mismo dato en varios PDFs distintos | Media (visión a futuro, fuera del MVP) | Editor / Calidad | No existe — edición manual documento a documento | Catálogo de datos atómicos compartidos (Fase 1, ver §8) |

---

## 4. Vista general del producto

### 4.1 Perspectiva del producto
Producto de reemplazo de un sistema legado interno de Maflow. En esta fase **no se fija arquitectura ni stack tecnológico definitivo** — eso corresponde a la fase de Elaboración, una vez identificados los casos de uso arquitectónicamente significativos y los riesgos técnicos. (Existe ya una orientación de stack — Node.js + PostgreSQL + Prisma + React — heredada de un proyecto anterior del mismo autor, a confirmar formalmente en Elaboración.)

### 4.2 Resumen de capacidades

| Beneficio para el usuario | Características que lo soportan |
|---|---|
| Encontrar documentación rápido | Navegación línea → pieza → fase, buscador transversal |
| Confianza en que el documento consultado es la versión vigente | Versionado con flujo de aprobación obligatorio, flag de obsoleto |
| Reutilización real de un documento entre varios ámbitos | Tabla de asignación polimórfica |
| Menor trabajo de mantenimiento documental | Catálogos maestros configurables (categoría, tipo, departamento) |
| Visor accesible desde planta | Visor de PDF/imágenes embebido, sin login |
| Gestión documental controlada | CRUD con histórico de versiones, en backoffice autenticado |
| Etiquetado de pieza sin salir del sistema | Generación de etiqueta en PDF desde el visor público, según plantilla configurable |
| Camino de evolución sin rediseño | Modelo de datos preparado para multi-planta y para datos atómicos compartidos, sin implementarlos aún |

### 4.3 Suposiciones y dependencias
- El visor público (rol Operario) no requiere login, igual que en el sistema legado; el backoffice (Editor, Administrador) sí requiere autenticación. Decidido — el mecanismo de autenticación concreto (usuarios propios, SSO...) se resuelve en Elaboración.
- Se asume almacenamiento de archivos por definir (disco local vs. object storage tipo S3/MinIO) — decisión técnica de Elaboración, no bloquea la visión del producto.
- Se asume que existe forma de poblar el catálogo inicial de líneas/piezas/fases/documentos, aunque no esté confirmado si el sistema legado permite exportación automática o si requerirá carga manual — a resolver antes de Construcción.
- No se asume presupuesto de licenciamiento de terceros.

---

## 5. Características del producto (Features)

Nivel alto, sin detalle de flujo (eso vive en los Casos de Uso):

1. **Navegación pública**: árbol línea → pieza → fase → operación, igual que el sistema legado. Cada nivel muestra tanto el enlace al siguiente como los documentos generales asignados a ese nivel — los documentos no cuelgan obligatoriamente del nivel más profundo (ver Feature 7).
2. **Buscador transversal**: por referencia, tipo de documento o línea — capacidad nueva, no existe hoy.
3. **Visor de documentos embebido**: PDF e imágenes, sin descarga obligatoria.
4. **Gestión de documentos (backoffice)**: alta, edición de ficha, flags (destacado, obsoleto, obligatorio de apertura).
5. **Versionado de documentos**: histórico de versiones por documento, con autor y fecha.
6. **Flujo de aprobación de versiones (obligatorio)**: toda versión nueva queda `pendiente` hasta que un Editor o Administrador (puede ser el propio autor) la aprueba o la rechaza; solo una versión `aprobada` se publica y es visible al Operario.
7. **Asignación de documentos a ámbitos**: un documento puede colgar de una línea, una pieza, una fase y/o una operación, sin duplicarse.
8. **Gestión de catálogos maestros**: categorías, tipos de documento y departamentos, configurables.
9. **Gestión de la estructura de producción**: alta/edición de líneas, piezas, fases y operaciones (hoja de ruta).
10. **Generación de etiquetas de identificación**: desde el visor público, el Operario rellena un formulario (código de operario, código de pieza, utillaje, orden de producción, tipo de etiqueta, cantidad) y obtiene un PDF con la etiqueta repetida tantas veces como copias solicitadas, según una de las plantillas de etiqueta configuradas por el Administrador. Qué representa exactamente cada dato impreso en la etiqueta y cómo se numeran las copias se define en los Casos de Uso.

---

## 6. Restricciones

- El visor público debe ser accesible vía navegador web sin cliente de escritorio.
- El sistema debe soportar el control de versión, aprobación y trazabilidad de autor/fecha que exige la documentación de calidad bajo IATF 16949. La aprobación es obligatoria por versión, aunque no se exige separación de funciones entre quien sube y quien aprueba (autoaprobación permitida — decisión consciente, no un descuido de seguridad).
- Debe ser desplegable de forma autónoma dentro de la infraestructura de Maflow/Boryszew, sin dependencia obligatoria de servicios propietarios de terceros para funcionar.
- El modelo de datos no debe cerrar la puerta a una futura extensión multi-planta (columna `planta_id` desde el origen, sin tabla `planta` completa en el MVP).

---

## 7. Rangos de calidad

| Atributo | Requisito |
|---|---|
| Usabilidad | Un Operario debe poder llegar de la línea a un documento concreto en el mismo número de pasos (o menos) que en el sistema legado |
| Disponibilidad | Orientado a uso en horario de planta; sin requisito de alta disponibilidad 24/7 en esta versión |
| Trazabilidad | Toda nueva versión de un documento debe quedar registrada con autor y fecha; toda aprobación/rechazo debe quedar registrada con el usuario que la resolvió y la fecha; solo una versión aprobada es visible en el visor público |
| Integridad | Un documento asignado a varios ámbitos (línea/pieza/fase/operación) debe seguir siendo un único registro y un único archivo — nunca copias divergentes |
| Portabilidad | El producto debe poder instalarse en un entorno nuevo sin dependencias ocultas de una infraestructura específica |

---

## 8. Precedencia y priorización

Prioridad de features para la primera versión operativa (MVP / Fase 0), de mayor a menor:

1. Modelo de datos y CRUD de la estructura de producción (línea, pieza, fase, operación)
2. Gestión de documentos con versionado, flujo de aprobación y flags (destacado/obsoleto/obligatorio)
3. Tabla de asignación de documentos a ámbitos (línea/pieza/fase/operación)
4. Visor público con navegación equivalente al sistema legado (solo versiones aprobadas)
5. Buscador transversal
6. Gestión de catálogos maestros (categoría, tipo, departamento)
7. Generación de etiquetas de identificación de pieza (incluye catálogo de tipos de etiqueta)

Fuera del MVP, como evolución explícita del producto (no descartada, solo secuenciada después):

- **Fase 1** — Catálogo de datos atómicos compartidos (parámetros de proceso, referencias de material) renderizados dinámicamente en vez de vivir dentro de un PDF.
- **Fase 2** — Dependencias y alertas: marcar automáticamente como "pendiente de revisión" los documentos que usan un dato atómico que ha cambiado.
- **Fase 3** — Extras: QR en puesto de trabajo, registro de lectura de documentos de obligada apertura, generación de PDF congelado para auditoría, integración con otros módulos internos (Cursos, GMAO, PRL).

---

## 9. Otros requisitos del producto

- **Idioma**: español (interfaz y documentación) en esta versión; internacionalización queda fuera de alcance inicial.
- **Preguntas abiertas para Elaboración**: mecanismo concreto de autenticación del backoffice (usuarios propios, SSO...), almacenamiento de archivos, volumetría real de líneas/piezas/documentos, listado completo de categorías/tipos/departamentos del sistema legado, viabilidad de migración automática de datos existentes.

---

## 10. Apéndice

- Glosario de términos → pendiente de crear.
- Modelo de Dominio (conceptual) → ver [modelo-dominio/](modelo-dominio/README.md).
- Contexto original del proyecto → [CONTEXT.md](../../CONTEXT.md).

---
