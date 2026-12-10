# Canvas de PBB aplicado a Check-In-Obra

**Fecha:** 2026-09-14 · **Fuente del método:** [El Canvas de PBB — Caroli.org](https://caroli.org/es/el-canvas-de-pbb/)
**Proyecto:** Check-In-Obra (capstone DuocUC) · **Base:** `docs/ESPECIFICACION.md` v1.1 y `README.md` de la rama `escaneo-e-importacion-masiva`

Este informe reconstruye el backlog de Check-In-Obra usando el Canvas de
**Product Backlog Building (PBB)**. Está pensado para cargarse en Claude
Desktop como contexto del proyecto: conecta cada persona (rol) con sus
funcionalidades y con los ítems de backlog (PBI) que ya existen en el sistema
o que faltan por construir, con trazabilidad a los requisitos funcionales
(`RF-*`) de la especificación.

---

## 1. Qué es el Canvas de PBB

El canvas tiene **tres bloques** que se completan de izquierda a derecha y se
leen luego como una historia de usuario:

| Bloque | Pregunta que responde | Se registra como |
|---|---|---|
| **1. Persona** | ¿Quién es, qué hace, qué espera? | Perfil breve: rol + necesidad + objetivo |
| **2. Funcionalidades** | ¿Qué interacción con el producto resuelve un problema de esa persona? | Post-it grande (funcionalidad) + desafío/beneficio |
| **3. PBI** | ¿Cuál es la primera unidad de trabajo para esa funcionalidad? ¿Y la segunda? | Acciones concretas y ejecutables |

Los tres bloques se conectan en una sola frase:

> **Como** [Persona], **quiero** [PBI], **para** [beneficio de la Funcionalidad].

En Check-In-Obra hay **cuatro personas** (los cuatro roles de `RolUsuario`), y
cada una tiene su propio canvas porque cada una "entra a su propia app"
(`main.dart` → `_paraElRol`): el bodeguero trabaja sobre una obra, el
administrador sobre la empresa entera, y ninguno de los dos ve la pantalla del
otro.

---

## 2. Panorama general

```mermaid
flowchart TB
    subgraph P["PERSONAS"]
        direction LR
        P1["👷 Bodeguero<br/>✅ construido"]
        P2["🧑‍💼 Administrador<br/>✅ construido"]
        P3["📐 Jefe de terreno<br/>⬜ pendiente"]
        P4["🧑‍🏭 Trabajador<br/>⬜ pendiente"]
    end

    subgraph F["FUNCIONALIDADES clave"]
        direction LR
        F1["Identificar personas<br/>y materiales al instante"]
        F2["Registrar trazabilidad<br/>de bodega"]
        F3["Dar de alta catálogos<br/>completos de una vez"]
        F4["Cubicar y controlar<br/>el presupuesto"]
        F5["Pedir sin ir a bodega<br/>a preguntar"]
    end

    P1 --> F1
    P1 --> F2
    P2 --> F3
    P2 --> F2
    P3 --> F4
    P4 --> F5
    P4 --> F1

    style P1 fill:#c8e6c9,stroke:#2e7d32
    style P2 fill:#c8e6c9,stroke:#2e7d32
    style P3 fill:#ffe0b2,stroke:#e65100
    style P4 fill:#ffe0b2,stroke:#e65100
```

Los roles en verde ya tienen shell y pantallas construidas
(`features/bodega/`, `features/admin/`); los roles en naranjo solo tienen
`PantallaRolPendiente` — el backend ya autentica y autoriza esos endpoints,
falta la interfaz.

---

## 3. Canvas — Persona: Bodeguero

### 3.1 Persona

> Encargado de bodega dentro de **una obra activa**, elegida al entrar y
> recordada por el teléfono. Trabaja con las manos ocupadas, a veces con
> guantes, y necesita responder tres preguntas todo el turno: **¿qué queda,
> qué salió, y quién lo tiene?** Espera identificar personas y materiales sin
> buscar en listas largas, y dejar registrado quién recibió qué.

### 3.2 Funcionalidades → PBI

```mermaid
flowchart LR
    PER["👷 Bodeguero"]

    subgraph F1["Identificar al trabajador<br/>sin preguntar el nombre"]
        F1D["Desafío: dos Marcelos en la obra,<br/>guantes puestos, sin señal"]
        F1B["Beneficio: entrega el material<br/>a quien realmente lo pidió"]
    end
    subgraph F2["Encontrar el material o<br/>herramienta correcta"]
        F2D["Desafío: buscar a mano entre<br/>materiales parecidos es lento"]
        F2B["Beneficio: llega directo a la<br/>ficha y al movimiento"]
    end
    subgraph F3["Registrar el movimiento<br/>con trazabilidad"]
        F3D["Desafío: el stock se descuadra<br/>si nadie anota bien"]
        F3B["Beneficio: el saldo siempre<br/>cuadra con el kardex"]
    end
    subgraph F4["Resolver solicitudes<br/>de la cuadrilla"]
        F4D["Desafío: aprobar a ciegas<br/>lo que el trabajador pidió"]
        F4B["Beneficio: decide cuánto entrega<br/>y por qué rechaza"]
    end

    PER --> F1
    PER --> F2
    PER --> F3
    PER --> F4

    F1 --> B1["Escanear la credencial QR<br/>con la cámara"]
    F1 --> B2["Ingresar el código<br/>manualmente si falla la cámara"]
    F1 --> B3["Ver nombre y RUT juntos<br/>en todo selector de personas"]

    F2 --> B4["Escanear código de barras<br/>del envase o el SKU"]
    F2 --> B5["Escanear la etiqueta<br/>de una herramienta"]
    F2 --> B6["Ir directo a prestar o a recibir<br/>según el estado de la herramienta"]

    F3 --> B7["Registrar recepción<br/>de material"]
    F3 --> B8["Registrar despacho<br/>indicando el receptor"]
    F3 --> B9["Registrar consumo<br/>con receptor opcional"]
    F3 --> B10["Ver el saldo resultante<br/>antes de confirmar"]

    F4 --> B11["Ver la cola de solicitudes<br/>pendientes"]
    F4 --> B12["Aprobar indicando<br/>cuánto se entrega"]
    F4 --> B13["Rechazar con motivo"]
```

### 3.3 Historias de usuario resultantes

| PBI | Historia de usuario | Trazabilidad |
|---|---|---|
| B1 | Como Bodeguero, quiero escanear la credencial QR de un trabajador, para identificarlo sin buscarlo en la lista de toda la obra | RF-B8, RF-M8 |
| B2 | Como Bodeguero, quiero ingresar el código a mano si la cámara falla, para no quedar bloqueado por una credencial mojada o sin permiso de cámara | RF-M11 |
| B3 | Como Bodeguero, quiero ver nombre y RUT juntos en cada selector de personas, para no confundir a dos trabajadores con el mismo nombre | RF-M2 |
| B4 | Como Bodeguero, quiero escanear el código de barras del envase o el SKU, para llegar directo a la ficha del material sin buscarlo a mano | RF-C8, RF-M10 |
| B5 | Como Bodeguero, quiero escanear la etiqueta de una herramienta, para ir directo a prestarla o recibirla según su estado | RF-E7, RF-M10 |
| B6 | Como Bodeguero, quiero que el escáner distinga si la herramienta está disponible o prestada, para no tener que decidir yo la acción | RF-M10 |
| B7–B9 | Como Bodeguero, quiero registrar recepción, despacho o consumo de material, para que el kardex quede fiel a lo que realmente pasó | RF-E1, RF-E2, RF-E3 |
| B10 | Como Bodeguero, quiero ver el saldo que va a quedar antes de confirmar un movimiento, para decidir con información y no a ciegas | RF-M1 |
| B11 | Como Bodeguero, quiero ver la cola de solicitudes de mi obra, para atenderlas en orden | RF-E16 |
| B12 | Como Bodeguero, quiero aprobar indicando cuánto entrego, para reflejar que muchas veces no alcanza para lo pedido completo | RF-E12, RF-E15, RF-M9 |
| B13 | Como Bodeguero, quiero rechazar una solicitud con motivo, para que el trabajador sepa por qué no se le entregó | RF-E13, RF-M9 |

**Estado:** las 13 PBI están **construidas** (backend + app), en
`features/bodega/` — pestañas Inicio, Bodega, Herramientas y Alertas.

---

## 4. Canvas — Persona: Administrador

### 4.1 Persona

> Dueño o encargado de la constructora completa, no de una obra puntual.
> Necesita saber **quién trabaja aquí, a qué precio compramos y qué obras
> están abiertas**. El catálogo de materiales de la empresa ya vive en una
> planilla Excel real, y cargarlo a mano en un teléfono —treinta y cuatro
> formularios y varios errores de dedo— se propaga a cada presupuesto que se
> arme después.

### 4.2 Funcionalidades → PBI

```mermaid
flowchart LR
    PER["🧑‍💼 Administrador"]

    subgraph F1["Dar de alta el catálogo<br/>completo de una vez"]
        F1D["Desafío: 34+ materiales,<br/>cargarlos uno a uno es lento y con errores"]
        F1B["Beneficio: el catálogo entra<br/>completo y validado en un solo paso"]
    end
    subgraph F2["Mantener el catálogo<br/>al día"]
    end
    subgraph F3["Administrar personas<br/>y obras"]
    end

    PER --> F1
    PER --> F2
    PER --> F3

    F1 --> C1["Descargar la plantilla<br/>de importación"]
    F1 --> C2["Subir la planilla y ver<br/>el informe fila por fila"]
    F1 --> C3["Confirmar solo si<br/>ninguna fila tiene error"]
    F1 --> C4["Importar herramientas<br/>igual que materiales"]

    F2 --> C5["Registrar el código de barras<br/>leyéndolo con la cámara al crear"]
    F2 --> C6["Editar precio y merma<br/>de un material"]
    F2 --> C7["Buscar un material por<br/>código de barras o SKU"]

    F3 --> C8["Crear usuarios con RUT,<br/>rol y PIN inicial"]
    F3 --> C9["Restablecer el PIN<br/>de un usuario"]
    F3 --> C10["Crear una obra y asignar<br/>jefe de terreno"]
    F3 --> C11["Cerrar una obra"]
```

### 4.3 Historias de usuario resultantes

| PBI | Historia de usuario | Trazabilidad |
|---|---|---|
| C1 | Como Administrador, quiero descargar la plantilla de importación con las columnas en orden, para no adivinar el formato que el sistema espera | RF-C10, RF-E18 |
| C2 | Como Administrador, quiero subir la planilla llena y ver un informe fila por fila, para saber exactamente qué está mal antes de comprometerme a importar | RF-C9, RF-M12 |
| C3 | Como Administrador, quiero que la importación sea todo o nada, para no dejar el catálogo a medias con filas dudosas | RN-31 |
| C4 | Como Administrador (o Bodeguero), quiero importar herramientas en masa igual que materiales, para dar de alta el inventario de herramientas de una vez | RF-E17 |
| C5 | Como Administrador, quiero leer el código de barras con la cámara al crear un material, para no teclear trece dígitos a mano | RF-C1 (app) |
| C6 | Como Administrador, quiero editar precio y merma de un material, para que el catálogo refleje el costo real y la pérdida esperada | RF-C2, RF-C3 |
| C7 | Como Administrador, quiero buscar un material por código de barras o SKU, para verificar antes de aprobar cambios de catálogo | RF-C8 |
| C8 | Como Administrador, quiero crear usuarios con RUT, rol y PIN inicial, para dar de alta a cada persona de la empresa | RF-A4 |
| C9 | Como Administrador, quiero restablecer el PIN de un usuario, para resolver el caso de un PIN olvidado sin perder el resto de sus datos | RF-A6 |
| C10 | Como Administrador, quiero crear una obra y asignar su jefe de terreno, para abrir un nuevo proyecto con responsable claro | RF-B1, RF-B2 |
| C11 | Como Administrador, quiero cerrar una obra, para fijar su desviación final una vez terminada | RF-B3 |

**Estado:** las 11 PBI están **construidas**, en `features/admin/` — pestañas
Obras, Materiales, Usuarios y Empresa (esta última con el acceso a
importación masiva).

---

## 5. Canvas — Persona: Jefe de terreno *(backlog pendiente)*

### 5.1 Persona

> Responsable técnico de una obra. Necesita saber **cuánto material lleva
> esta partida y cómo va la desviación** entre lo presupuestado y lo
> realmente gastado, antes de que la obra cierre y ya no se pueda corregir
> nada.

### 5.2 Funcionalidades → PBI

```mermaid
flowchart LR
    PER["📐 Jefe de terreno"]

    subgraph F1["Cubicar una partida"]
    end
    subgraph F2["Armar y congelar<br/>el presupuesto"]
    end
    subgraph F3["Ver la desviación<br/>a tiempo"]
    end

    PER --> F1 --> F2 --> F3

    F1 --> D1["Crear una partida con<br/>ancho, alto y separación"]
    F1 --> D2["Cubicar: calcular ítems<br/>con merma aplicada"]
    F1 --> D3["Consultar los ítems<br/>cubicados de una partida"]

    F2 --> D4["Crear el presupuesto<br/>de la obra"]
    F2 --> D5["Agregar ítems tomando<br/>el precio vigente del catálogo"]
    F2 --> D6["Aprobar el presupuesto"]
    F2 --> D7["Congelar el presupuesto<br/>aprobado"]

    F3 --> D8["Ver desviación % ejecutado<br/>vs. presupuestado"]
    F3 --> D9["Ver merma real<br/>vs. merma estimada"]
```

### 5.3 Historias de usuario resultantes

| PBI | Historia de usuario | Trazabilidad | Estado |
|---|---|---|---|
| D1 | Como Jefe de terreno, quiero crear una partida con su geometría, para poder cubicarla después | RF-C4 | 🟡 backend listo |
| D2 | Como Jefe de terreno, quiero cubicar una partida, para saber qué materiales y cuántos lleva, con merma incluida | RF-C6 | 🟡 backend listo |
| D3 | Como Jefe de terreno, quiero consultar los ítems cubicados, para revisar el cálculo antes de presupuestar | RF-C7 | 🟡 backend listo |
| D4–D5 | Como Jefe de terreno, quiero crear el presupuesto y agregar ítems al precio vigente, para tener una base de comparación | RF-D1, RF-D2 | 🟡 backend listo |
| D6–D7 | Como Jefe de terreno, quiero aprobar y luego congelar el presupuesto, para fijar la referencia contra la que se mide la desviación | RF-D4, RF-D5 | 🟡 backend listo |
| D8–D9 | Como Jefe de terreno, quiero ver la desviación y la diferencia de merma real vs. estimada, para corregir mientras la obra sigue abierta | RF-D6 | 🟡 backend listo |

**Estado:** el backend soporta las 9 PBI (endpoints `RF-C4…C7`, `RF-D1…D6`);
falta la pantalla completa en la app (`PantallaRolPendiente` hoy). Es el
próximo bloque de backlog más grande — cierra el objetivo central del
proyecto ("exponer la desviación mientras todavía es corregible").

---

## 6. Canvas — Persona: Trabajador *(backlog pendiente)*

### 6.1 Persona

> Ejecuta la obra en terreno. Necesita **pedir material o herramienta sin ir
> a preguntar a bodega**, identificarse rápido y saber qué tiene prestado.

### 6.2 Funcionalidades → PBI

```mermaid
flowchart LR
    PER["🧑‍🏭 Trabajador"]

    subgraph F1["Identificarse<br/>en bodega"]
    end
    subgraph F2["Pedir sin<br/>ir a bodega"]
    end
    subgraph F3["Saber qué<br/>tiene prestado"]
    end

    PER --> F1
    PER --> F2
    PER --> F3

    F1 --> E1["Mostrar la credencial QR<br/>en el teléfono"]
    F1 --> E2["Entrar solo con PIN,<br/>teléfono ya lo recuerda"]

    F2 --> E3["Solicitar material<br/>indicando cantidad"]
    F2 --> E4["Solicitar una herramienta"]
    F2 --> E5["Ver el estado de mi<br/>solicitud: pendiente/aprobada/rechazada"]

    F3 --> E6["Listar mis préstamos<br/>de herramienta abiertos"]
    F3 --> E7["Ver el motivo si me<br/>rechazaron una solicitud"]
```

### 6.3 Historias de usuario resultantes

| PBI | Historia de usuario | Trazabilidad | Estado |
|---|---|---|---|
| E1 | Como Trabajador, quiero mostrar mi credencial QR, para que el bodeguero me identifique sin escribir mi nombre | RF-B9 (renovación), modelo `credencial_qr` | ⬜ falta pantalla |
| E2 | Como Trabajador, quiero entrar solo con PIN, para no escribir un correo con guantes puestos | RF-A2, RF-M5 | ✅ backend / ⬜ app específica de este rol |
| E3 | Como Trabajador, quiero solicitar material indicando cantidad, para pedir sin ir a bodega | RF-E14 | 🟡 backend listo |
| E4 | Como Trabajador, quiero solicitar una herramienta, para no depender de encontrar al bodeguero libre | RF-E11 | 🟡 backend listo |
| E5 | Como Trabajador, quiero ver el estado de mi solicitud, para saber si ya puedo pasar a retirar | RF-E16 | ✅ backend listo |
| E6 | Como Trabajador, quiero listar mis préstamos abiertos, para saber qué debo devolver | RF-E10 | ✅ backend listo |
| E7 | Como Trabajador, quiero ver el motivo de un rechazo, para saber qué corregir en mi próximo pedido | dato ya en `motivo_rechazo` | ✅ backend listo |

**Estado:** el backend cubre las 7 PBI; falta por completo la app de este
rol. Es el segundo bloque de backlog pendiente, y es lo que le falta al ciclo
de solicitudes para funcionar de punta a punta (hoy el Bodeguero puede
aprobar, pero el Trabajador no puede pedir desde su teléfono).

---

## 7. Cómo leer este canvas en Claude Desktop

- Las secciones 3 y 4 (Bodeguero, Administrador) documentan **backlog ya
  entregado** — útiles para explicar qué existe y por qué, sin releer código.
- Las secciones 5 y 6 (Jefe de terreno, Trabajador) son **backlog a
  construir**: cada PBI ahí es candidato directo a nueva rama/tarea, porque el
  backend ya lo soporta y solo falta la interfaz.
- Cada fila de historia de usuario trae su ID de requisito (`RF-*`, `RN-*`)
  para saltar directo a `docs/ESPECIFICACION.md` si se necesita el detalle de
  reglas de negocio o el endpoint exacto.
- Los diagramas son Mermaid: se renderizan directamente en Claude Desktop y
  en GitHub sin herramientas adicionales.
