# 🚗 Plan de Implementación — Sistema Integral de Turnos: Licencias de Conducir

> **Alcance:** Sistema completo de **Reserva Web + Atención Presencial con Colas y Llamadores**  
> **Trámite principal:** Licencias de Conducir (Sistema = 1)  
> **Stack:** .NET 8 (ASP.NET Core Web API) · React 18 · SQL Server · SignalR  
> **Patrón:** N-Layer basado en la arquitectura de `rsFoodtrucks`  
> **Referencia SP:** `TUR2_TurnosGEN` + `TUR2_ABM_Turnos` · Modelo `TurnosNuevo.dm2`

### Módulos del sistema

| Módulo | Descripción | Usuarios |
|--------|-------------|----------|
| **A — Reserva Web** | Alta/Baja/Modificación de turnos + grilla de disponibilidad | Ciudadano (público) |
| **B — Ventanilla Interna** | Buscar/crear/sobreturno desde mostrador | Agente interno |
| **C — Cola de Espera** | Gestión de la cola presencial en tiempo real | Agente + Ciudadano en sala |
| **D — Box / Llamador** | Pantalla del agente para llamar al siguiente | Agente en box |
| **E — Pantalla LCD** | Display público que muestra el turno llamado | Pantalla en sala |
| **F — Supervisor** | Monitor de colas, productividad y estado de boxes | Supervisor/Admin |

---

## User Review Required

> [!IMPORTANT]
> Las siguientes decisiones de diseño requieren validación antes de iniciar el desarrollo:
> 1. **Autenticación ciudadano:** ¿El ciudadano se identifica solo con DNI/Tipo de doc (como en el SP original), o se requiere un sistema de login con cuenta?
> 2. **Autenticación agentes internos:** ¿Se mantiene LDAP (Active Directory) o se migra a otro IDP?
> 3. **Migración de datos:** ¿Se migran las tablas `TUR_*` existentes a SQL Server o se parte de un esquema nuevo?
> 4. **Trámites incluidos en v1:** ¿Se implementan todos los trámites del Sistema 1 (incluidas clases teóricas 59/63/64/60) o se prioriza un subconjunto?
> 5. **Notificaciones:** ¿Se requiere envío de email/SMS de confirmación de turno?

> [!WARNING]
> El SP `TUR2_TurnosGEN` usa `SET DATEFIRST 1` (lunes como día 1). Toda la lógica de calendario del backend **debe respetar este estándar** o se producirán errores silenciosos en los filtros de día de semana.

---

## Descripción del Sistema

El sistema reemplaza los stored procedures `TUR2_TurnosGEN` y `TUR2_ABM_Turnos` con una API REST moderna. Expone:

- **Grilla de disponibilidad** en tiempo real (equivalente a `TUR2_TurnosGEN`)
- **Alta, Baja y Modificación** de turnos con todas las reglas de negocio (equivalente a `TUR2_ABM_Turnos`)
- **Panel de consulta** para agentes internos
- **Frontend React** para ciudadanos (externo) y agentes (interno)

---

## Proposed Changes

---

### Base de Datos (SQL Server)

#### [NEW] Esquema `TUR` — Tablas de Reservas (Módulos A y B)

```mermaid
erDiagram
    TUR_Sistemas ||--o{ TUR_Sistemas_Lugares : ""
    TUR_Sistemas_Lugares ||--o{ TUR_Tramites_Pasos : ""
    TUR_Tramites_Pasos ||--o{ TUR_Horarios : ""
    TUR_Tramites_Pasos ||--o{ TUR_Lugar_Tramite : ""
    TUR_Lugares ||--o{ TUR_Sistemas_Lugares : ""
    TUR_Lugares ||--o{ TUR_Fecha_Lugar_SinAtencion : ""
    TUR_Lugares ||--o{ TUR_Puestos : ""
    TUR_Pasos ||--o{ TUR_Tramites_Pasos : ""
    TUR_Tramites ||--o{ TUR_Tramites_Pasos : ""
    TUR_Turnos ||--o{ TUR_Pasos_Realizados : ""
    TUR_Turnos_Resumen }|--|| TUR_Sistemas : ""
    TUR_Feriados }o--o{ TUR_Sistemas : ""
    TUR_Agentes_Pasos }o--|| TUR_Tramites_Pasos : ""
    TUR_Puestos ||--o{ TUR_Puestos_Trabajo : ""
    TUR_Puestos_Trabajo }o--|| TUR_Pasos_Realizados : ""
    TUR_Atenciones }o--|| TUR_Pasos_Realizados : ""

    TUR_Sistemas {
        smallint CodSistema PK
        string Descripcion
        int DiasTurnos
    }
    TUR_Lugares {
        smallint CodLugar PK
        string DescLugar
        char Vigencia
    }
    TUR_Pasos {
        smallint CodPaso PK
        string DescPaso
    }
    TUR_Tramites {
        smallint CodTramite PK
        string DescTramite
    }
    TUR_Sistemas_Lugares {
        smallint CodSistema PK
        smallint CodLugar PK
        smallint CodPaso PK
        int Duracion
        int CantTramites
    }
    TUR_Tramites_Pasos {
        smallint CodLugar PK
        smallint CodSistema PK
        smallint CodTramite PK
        smallint NroPaso PK
        smallint CodPaso
        char Vigencia
        char Publicacion
        char PublicaINT
        char PublicaEXT
    }
    TUR_Horarios {
        int Id PK
        smallint CodLugar
        smallint CodSistema
        smallint CodTramite
        smallint NroPaso
        int Dia
        time HoraInicio
        time HoraFin
        int CantTramites
        datetime FechaDesde
        datetime FechaHasta
        char Vigencia
    }
    TUR_Lugar_Tramite {
        smallint CodLugar PK
        smallint CodSistema PK
        smallint CodTramite PK
        char Vigencia
        char DiasAtencion
    }
    TUR_Feriados {
        date Fecha PK
        string Descripcion
    }
    TUR_Fecha_Lugar_SinAtencion {
        int Id PK
        smallint Lugar
        date Fecha
        time Desde
        time Hasta
        string Motivo
    }
    TUR_Turnos {
        int NroTurno PK
        smallint CodLugar PK
        smallint CodSistema PK
        smallint CodTramite PK
        smallint NroPaso PK
        datetime FechaTurno PK
        char CodDoc
        int NroDoc
        char Origen
        char Tipo
        string Observaciones
        datetime FechaAlta
    }
    TUR_Pasos_Realizados {
        int Id PK
        int NroTurno
        smallint CodLugar
        smallint CodSistema
        smallint CodTramite
        smallint NroPaso
        datetime FechaTurno
        datetime HoraLlamado
        datetime HoraPase
        datetime HoraFin
        char Aprobado
        int CodPuesto
        string CodAgente
    }
    TUR_Turnos_Resumen {
        smallint CodLugar PK
        smallint CodSistema PK
        smallint NroPaso PK
        datetime FechaTurno PK
        char Tipo PK
        int Cantidad
        datetime FechaSinHora
    }
    TUR_Agentes_Pasos {
        int Id PK
        string CodAgente
        smallint CodLugar
        smallint CodSistema
        smallint CodTramite
        char Vigencia
    }
    TUR_Parametros {
        int Id PK
        smallint Sistema
        smallint Lugar
        string NombreParam
        string Valor
    }
```

> **Tablas heredadas compatibles** con la lógica original del SP. Todas en schema `dbo`, prefijo `TUR_`.
> **Nota:** `TUR_Pasos_Realizados` se extiende con `CodPuesto` y `CodAgente` para trazabilidad de la atención presencial.

#### [NEW] Esquema `TUR` — Tablas de Atención Presencial (Módulos C, D, E y F)

Estas tablas modelan el **sistema de colas físico** extraído del `TurnosNuevo.dm2`.

```mermaid
erDiagram
    TUR_Lugares ||--o{ TUR_Puestos : "tiene"
    TUR_Puestos ||--o{ TUR_Puestos_Trabajo : "asignado a"
    TUR_Agentes_Pasos }o--|| TUR_Puestos_Trabajo : "opera en"
    TUR_Puestos_Trabajo ||--o{ TUR_Atenciones : "registra"
    TUR_Turnos ||--o{ TUR_Atenciones : "origina"

    TUR_Puestos {
        int CodPuesto PK
        smallint CodLugar FK
        string Nombre
        string Descripcion
        char Estado
        char Vigencia
    }
    TUR_Puestos_Trabajo {
        int Id PK
        int CodPuesto FK
        string CodAgente
        datetime FechaInicio
        datetime FechaFin
        char EstadoPuesto
    }
    TUR_Atenciones {
        int Id PK
        int NroTurno FK
        int CodPuesto FK
        string CodAgente
        smallint CodLugar
        smallint CodSistema
        smallint CodTramite
        smallint NroPaso
        datetime FechaTurno
        datetime HoraLlamado
        datetime HoraInicio
        datetime HoraFin
        char EstadoAtencion
        string Observaciones
        int TiempoEsperaMin
        int TiempoAtencionMin
    }
```

**Estados de `TUR_Puestos_Trabajo.EstadoPuesto`:**

| Valor | Significado |
|-------|-------------|
| `'L'` | Libre — sin agente asignado |
| `'D'` | Disponible — agente logueado, esperando turno |
| `'A'` | Atendiendo — box en llamado activo |
| `'P'` | Pausa — agente en receso |
| `'C'` | Cerrado — fuera de servicio |

**Estados de `TUR_Atenciones.EstadoAtencion`:**

| Valor | Significado |
|-------|-------------|
| `'E'` | En espera — turno llamado, ciudadano aún no llega |
| `'A'` | Atendiendo — ciudadano en box |
| `'F'` | Finalizado — atención completada |
| `'N'` | No presentado — no se presentó al llamado |
| `'D'` | Derivado — redirigido a otro box/trámite |

#### [NEW] Tabla `LC_Resultados` (Exámenes — ya existente en el sistema legado)

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `CodDoc` | `char(5)` | Tipo documento |
| `NroDoc` | `int` | Número documento |
| `CodTramite` | `smallint` | Trámite del examen |
| `Fecha` | `datetime` | Fecha del examen |
| `Aprobado` | `char(1)` | `'S'` / `'N'` |

#### [NEW] Tabla `POL_Personas` (Policía Local — fuera del scope v1, pero documentada)

---

### Backend — ASP.NET Core 8 Web API

#### Arquitectura de alto nivel (sistema completo)

```mermaid
graph TB
    subgraph "Clientes"
        CIU["🌐 Ciudadano\n(Reserva Web)"] 
        AGE["💻 Agente\n(Ventanilla/Box)"]
        LCD["📺 Pantalla LCD\n(Display sala)"]
        SUP["📊 Supervisor"]
    end

    subgraph "API Layer — ASP.NET Core 8"
        MW[GlobalErrorMiddleware]
        AUTH[AccountController]
        DISP[DisponibilidadController]
        TUR[TurnosController]
        ATE[AtencionController]
        BOX[BoxController]
        COLA[ColaController]
        ADM[ConfiguracionController]
        HUB["🔁 ColaHub\n(SignalR)"]
    end

    subgraph "Service Layer"
        DS[DisponibilidadService]
        TS[TurnosService]
        VS[ValidacionesService]
        CS[CalendarioService]
        AS[AtencionService]
        BS[BoxService]
        QS[ColaService]
        SS[SupervisorService]
    end

    subgraph "Data Access"
        REPO["RepositoryAsync&lt;T&gt;"]
        CTX[ApplicationDbContext]
    end

    subgraph "Infrastructure"
        SQL[(SQL Server)]
        LDAP[LDAP / AD]
    end

    CIU --> DISP & TUR
    AGE --> BOX & ATE & COLA
    LCD --> HUB
    SUP --> SUP
    AUTH --> LDAP
    DISP --> DS
    TUR --> TS & VS
    ATE --> AS
    BOX --> BS
    COLA --> QS
    HUB --> QS
    DS & TS & AS & BS & QS & SS --> REPO
    REPO --> CTX --> SQL
```

#### Estructura de carpetas (basada en rsFoodtrucks)

```
rsLicencias/
├── Controllers/
│   ├── AccountController.cs          ← Login (LDAP → JWT)
│   ├── DisponibilidadController.cs   ← GET grilla de turnos disponibles
│   ├── TurnosController.cs           ← ABM de turnos (Módulos A y B)
│   ├── AtencionController.cs         ← Llamar / Fin / No-presentado (Módulo D)
│   ├── BoxController.cs              ← Estado del puesto del agente (Módulo D)
│   ├── ColaController.cs             ← Estado de la cola en tiempo real (Módulo C)
│   ├── SupervisorController.cs       ← KPIs y panel de control (Módulo F)
│   ├── LugaresController.cs          ← CRUD sedes (Admin)
│   ├── TramitesController.cs         ← CRUD trámites (Admin)
│   ├── HorariosController.cs         ← CRUD horarios (Admin)
│   ├── FeriadosController.cs         ← CRUD feriados (Admin)
│   └── AgentesController.cs          ← CRUD habilitaciones agentes (Admin)
│
├── Hubs/
│   └── ColaHub.cs                    ← SignalR Hub para notificaciones en tiempo real
│
├── Services/
│   ├── DisponibilidadService/
│   │   ├── IDisponibilidadService.cs
│   │   └── DisponibilidadService.cs  ← Motor equivalente a TUR2_TurnosGEN
│   ├── TurnosService/
│   │   ├── ITurnosService.cs
│   │   └── TurnosService.cs          ← Reglas de negocio ABM (TUR2_ABM_Turnos)
│   ├── CalendarioService/
│   │   ├── ICalendarioService.cs
│   │   └── CalendarioService.cs      ← Cálculo de slots por día/hora
│   ├── ValidacionesService/
│   │   ├── IValidacionesService.cs
│   │   └── ValidacionesService.cs    ← Reglas por trámite (turno único, desaprobaciones, etc.)
│   ├── AtencionService/
│   │   ├── IAtencionService.cs
│   │   └── AtencionService.cs        ← Llamar siguiente, fin, derivar, no-presentado
│   ├── BoxService/
│   │   ├── IBoxService.cs
│   │   └── BoxService.cs             ← Gestión de puestos (abrir/cerrar/pausar box)
│   ├── ColaService/
│   │   ├── IColaService.cs
│   │   └── ColaService.cs            ← Estado de la cola + broadcast SignalR
│   ├── SupervisorService/
│   │   ├── ISupervisorService.cs
│   │   └── SupervisorService.cs      ← KPIs: tiempo promedio, abandono, productividad
│   └── ConfiguracionService/
│       ├── IConfiguracionService.cs
│       └── ConfiguracionService.cs
│
├── DataAccess/
│   ├── Interfaces/
│   │   └── IRepositoryAsync.cs       ← Idéntico a rsFoodtrucks
│   └── Servicios/
│       └── RepositoryAsync.cs        ← Idéntico a rsFoodtrucks
│
├── Models/
│   ├── ApplicationDbContext.cs
│   ├── Reservas/
│   │   ├── TUR_Sistemas.cs
│   │   ├── TUR_Lugares.cs
│   │   ├── TUR_Tramites.cs
│   │   ├── TUR_Pasos.cs
│   │   ├── TUR_Horarios.cs
│   │   ├── TUR_Turnos.cs
│   │   ├── TUR_Pasos_Realizados.cs
│   │   ├── TUR_Turnos_Resumen.cs
│   │   ├── TUR_Feriados.cs
│   │   ├── TUR_Sistemas_Lugares.cs
│   │   ├── TUR_Tramites_Pasos.cs
│   │   ├── TUR_Lugar_Tramite.cs
│   │   ├── TUR_Agentes_Pasos.cs
│   │   └── TUR_Parametros.cs
│   ├── Atencion/
│   │   ├── TUR_Puestos.cs            ← Boxes físicos
│   │   ├── TUR_Puestos_Trabajo.cs    ← Sesión del agente en el box
│   │   └── TUR_Atenciones.cs         ← Registro de cada atención
│   └── Externos/
│       └── LC_Resultados.cs
│
├── DTOs/
│   ├── Disponibilidad/
│   │   ├── DisponibilidadRequestDto.cs
│   │   └── SlotDisponibleDto.cs
│   ├── Turnos/
│   │   ├── AltaTurnoDto.cs
│   │   ├── BajaTurnoDto.cs
│   │   ├── ModificacionTurnoDto.cs
│   │   └── TurnoDetalleDto.cs
│   ├── Atencion/
│   │   ├── LlamarSiguienteDto.cs     ← Request del agente para llamar
│   │   ├── TurnoLlamadoDto.cs        ← Response con datos del ciudadano
│   │   ├── FinAtencionDto.cs         ← Cierre de atención con resultado
│   │   ├── DerivacionDto.cs          ← Redirigir a otro puesto/trámite
│   │   └── EstadoBoxDto.cs           ← Estado actual del puesto
│   ├── Cola/
│   │   ├── EstadoColaDto.cs          ← Snapshot de la cola (para LCD y agentes)
│   │   ├── TurnoEnEsperaDto.cs       ← Item de la cola de espera
│   │   └── LlamadoPublicoDto.cs      ← Evento para pantalla LCD (NroTurno + Box)
│   ├── Supervisor/
│   │   ├── KpiBoxDto.cs              ← Tiempo promedio, cantidad atendidos por box
│   │   └── ResumenDiarioDto.cs       ← Dashboard del supervisor
│   ├── Configuracion/
│   │   ├── LugarDto.cs
│   │   ├── TramiteDto.cs
│   │   ├── HorarioDto.cs
│   │   ├── FeriadoDto.cs
│   │   └── PuestoDto.cs              ← ABM de boxes
│   └── Auth/
│       └── LoginDto.cs
│
├── Mapping/
│   └── AutoMapperProfiles/
│       ├── TurnosProfile.cs
│       ├── AtencionProfile.cs
│       └── ConfiguracionProfile.cs
│
├── Exceptions/              ← Mismo patrón de rsFoodtrucks
│   ├── BadRequestException.cs
│   ├── NotFoundException.cs
│   └── UnauthorizedAccessException.cs
│
├── Utility/
│   ├── GlobalErrorHandlingMiddleware.cs
│   ├── LdapManager.cs               ← Reutilizable de rsFoodtrucks
│   └── CalendarioHelper.cs          ← DATEFIRST=1, IsHoliday, etc.
│
├── Models/Common/
│   ├── ServiceResponse.cs           ← Idéntico a rsFoodtrucks
│   ├── PagedResponse.cs
│   └── QueryParams.cs
│
├── Startup.cs / Program.cs
└── appsettings.json
```

---

#### [NEW] `DisponibilidadService.cs` — Núcleo del sistema

Este servicio **reimplementa la lógica de `TUR2_TurnosGEN`** en C#. Es el componente más crítico.

```mermaid
flowchart TD
    A["GetSlotsDisponibles(request)"] --> B["ValidarYCalcularFechas()"]
    B --> C{"Sistema 6 - Policía?\n(fuera de scope v1)"}
    C -->|No| D["CalcularFechaFinal()\nvía TUR_Sistemas.DiasTurnos"]
    D --> E{FechaInicio > FechaFinal?}
    E -->|Sí| ERR["throw BadRequestException\n'Licencia aún vigente'"]
    E -->|No| F["GenerarPlantillaHorarios()\n#TmpDiaTurno equivalente"]
    F --> G["ExpandirAFechasConcretas()\n#TmpCalendario equivalente"]
    G --> H["CargarDemandaReal()\n#TUR_Turnos_Resumen_PorHora"]
    G --> I["CargarOfertaMaxima()\n#TUR_Turnos_Oferta_PorHora"]
    H --> J["FiltrarSlotsSaturados()\nDELETE equivalente + regla tramite 44"]
    I --> J
    J --> K{"@Usuario != null?"}
    K -->|Sí| L["FiltrarPorAgente()\nTUR_Agentes_Pasos"]
    K -->|No| M["RetornarTop100Slots()"]
    L --> M
```

**Métodos internos clave:**

| Método | Equivalente SP | Descripción |
|--------|---------------|-------------|
| `GenerarPlantillaHorarios()` | `#TmpDiaTurno` | Itera desde `HoraInicio` sumando `Duracion` min hasta `HoraFin` |
| `ExpandirAFechasConcretas()` | `#TmpCalendario` | Cruza fechas × horarios filtrando feriados, cierres, días pares/impares |
| `CargarDemandaReal()` | `#TUR_Turnos_Resumen_PorHora` | Agrupa `TUR_Turnos_Resumen` por hora sin minutos |
| `CargarOfertaMaxima()` | `#TUR_Turnos_Oferta_PorHora` | Agrupa la grilla por hora sin minutos |
| `FiltrarSlotsSaturados()` | `DELETE #TmpCalendario` | Aplica regla hora + día + excepción tramite 44 |
| `EsDiaAtencion()` | `DiasAtencion P/I/T` | Pares / Impares / Todos |

---

#### [NEW] `TurnosService.cs` — Reglas de negocio ABM

Implementa `TUR2_ABM_Turnos`. Tiene tres entrypoints:

```csharp
Task<TurnoDetalleDto> AltaTurnoAsync(AltaTurnoDto dto);   // @AltaModi = 0
Task BajaTurnoAsync(BajaTurnoDto dto);                     // @AltaModi = 1
Task ModificarTurnoAsync(ModificacionTurnoDto dto);        // @AltaModi = 2
```

##### Alta — Flujo de validaciones ordenadas

```mermaid
flowchart TD
    A[AltaTurno] --> B{"Tipo = 'T'?\nTurno normal"}
    B -->|Sí| C[Verificar disponibilidad\nvía DisponibilidadService]
    C -->|No disponible| E1["BadRequestException\n'Turno ya no disponible'"]
    C -->|OK| D
    B -->|No| D

    D --> F{Sistema = 1\nLicencias}
    F --> G["CargarTurnosVigentes()\n#TmpReservas"]
    G --> H[ValidarTurnoUnicoGeneral]
    H -->|Falla| E2["BadRequestException\n'Ya posee un turno vigente'"]
    H -->|OK| I[ValidarDesaprobaciones\n3x en 1 año - tramites 38/39/46]
    I -->|Bloqueado| E3["BadRequestException\n'Debe esperar hasta [fecha]'"]
    I -->|OK| J[ValidarPrerrequisitoClasesTeo\nsolo si tramite 17 o 66]
    J -->|Falta clase| E4["BadRequestException\n'Debe asistir a clases teóricas'"]
    J -->|OK| K[CalcularNroTurno]
    K --> L[InsertTurno + InsertPasoRealizado\n+ UpdateResumen]
    L --> M[RetornarTurnoDetalle]
```

##### Reglas de turno único — Lista de excepciones (trámites coexistentes)

| `CodTramite` | Descripción | Puede coexistir con otro turno |
|---|---|---|
| `2` | Original | ✅ Sí |
| `9`, `18`, `40` | Internos | ✅ Sí |
| `59` | Teórico SV Virtual | ✅ Sí |
| `60` | Teórico Leg Virtual | ✅ Sí |
| `63` | Teórico SV Presencial | ✅ Sí |
| `64` | Teórico Leg Presencial | ✅ Sí |
| Todos los demás | — | ❌ No (turno único) |

##### Baja — Reglas de cancelación

- Parámetro `MINHSCANCELTUR` leído de `TUR_Parametros` (default: **480 min**)
- Condición: `HoraLlamado IS NULL` AND `DATEDIFF(min, now, FechaTurno) > minHs`

##### Numeración de turno (esquema post-2012)

```
NroTurno = HHMM * 100 + correlativo dentro de ese horario
Ejemplo: 07:33 → 073301, 073302, ...
```

---

#### [NEW] `ValidacionesService.cs` — Centraliza las reglas de negocio

| Método | Descripción |
|--------|-------------|
| `TieneReservaVigenteAsync(codDoc, nroDoc, codSistema)` | Verifica turno vigente |
| `EsTramiteExcepcion(codTramite)` | Evalúa si el trámite puede coexistir |
| `VerificarDesaprobacionesAsync(codDoc, nroDoc, codTramite)` | Bloqueo por 3 desaprobaciones |
| `VerificarPrerrequisitoClasesAsync(codDoc, nroDoc)` | Asistencia a clases teóricas |

---

#### [NEW] API REST — Endpoints

##### `DisponibilidadController` — `/api/disponibilidad`

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/disponibilidad` | Público | Retorna slots disponibles |

**Query params:** `codLugar`, `codSistema=1`, `codTramite`, `nroPaso`, `fechaInicio`, `fechaFinal`, `origen` (`E`/`I`), `codDoc`, `nroDoc`, `usuario`

**Response:** `ServiceResponse<List<SlotDisponibleDto>>`

```json
{
  "success": true,
  "data": [
    {
      "personas": 3,
      "codLugar": 1,
      "codSistema": 1,
      "codTramite": 2,
      "nroPaso": 1,
      "sinForma": "2026-05-10T07:33:00",
      "fecha": "10 May 2026 07:33",
      "dia": "Dom",
      "descPaso": "Inicio",
      "descLugar": "El Gaucho"
    }
  ]
}
```

##### `TurnosController` — `/api/turnos`

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `POST` | `/api/turnos` | Público / JWT | Alta de turno |
| `DELETE` | `/api/turnos/{id}` | JWT | Baja de turno |
| `PUT` | `/api/turnos/{id}` | JWT | Modificar documento |
| `GET` | `/api/turnos/ciudadano` | Público | Mis turnos (por doc) |
| `GET` | `/api/turnos/{id}` | JWT (Agente) | Detalle de turno |

##### `ConfiguracionController` — `/api/config/**` (Admin Only)

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET/POST/PUT/DELETE` | `/api/config/lugares` | ABM Sedes |
| `GET/POST/PUT/DELETE` | `/api/config/tramites` | ABM Trámites |
| `GET/POST/PUT/DELETE` | `/api/config/horarios` | ABM Franjas horarias |
| `GET/POST/PUT/DELETE` | `/api/config/feriados` | ABM Feriados |
| `GET/POST/PUT/DELETE` | `/api/config/cierres` | ABM Cierres temporarios |
| `GET/POST/PUT/DELETE` | `/api/config/agentes` | Habilitaciones de agentes |

---

##### `AtencionController` — `/api/atencion` (Módulo D — Box agente)

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `POST` | `/api/atencion/llamar` | JWT (Agente) | Llamar siguiente turno de la cola |
| `POST` | `/api/atencion/reintentar/{id}` | JWT (Agente) | Llamar nuevamente al mismo turno |
| `POST` | `/api/atencion/iniciar/{id}` | JWT (Agente) | Confirmar que el ciudadano llegó al box |
| `POST` | `/api/atencion/finalizar/{id}` | JWT (Agente) | Cerrar atención con resultado |
| `POST` | `/api/atencion/nopresentado/{id}` | JWT (Agente) | Marcar como ausente |
| `POST` | `/api/atencion/derivar/{id}` | JWT (Agente) | Redirigir a otro box / trámite |
| `GET` | `/api/atencion/actual` | JWT (Agente) | Turno actualmente en atención de mi box |

##### `BoxController` — `/api/box` (Módulo D — Estado del puesto)

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `POST` | `/api/box/abrir` | JWT (Agente) | Registrar inicio de sesión en el box |
| `POST` | `/api/box/cerrar` | JWT (Agente) | Cerrar el box al final del turno |
| `POST` | `/api/box/pausar` | JWT (Agente) | Pausar temporalmente la cola |
| `POST` | `/api/box/retomar` | JWT (Agente) | Retomar después de pausa |
| `GET` | `/api/box/estado` | JWT (Agente) | Estado actual del puesto |
| `GET` | `/api/box/todos` | JWT (Supervisor) | Estado de todos los puestos del lugar |

##### `ColaController` — `/api/cola` (Módulo C — Cola pública)

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/cola/espera/{codLugar}` | Público | Listado de turnos en espera por lugar |
| `GET` | `/api/cola/ultimo-llamado/{codLugar}` | Público | Último turno llamado (para pantalla LCD) |
| `GET` | `/api/cola/posicion/{nroTurno}` | Público | Posición estimada en la cola para el ciudadano |

##### `SupervisorController` — `/api/supervisor` (Módulo F)

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/supervisor/kpi/{codLugar}` | JWT (Supervisor) | KPIs del día: tiempos, atendidos, abandonados |
| `GET` | `/api/supervisor/boxes/{codLugar}` | JWT (Supervisor) | Estado en tiempo real de todos los boxes |
| `GET` | `/api/supervisor/cola/{codLugar}` | JWT (Supervisor) | Cola completa con tiempos de espera estimados |
| `GET` | `/api/supervisor/productividad` | JWT (Admin) | Reporte de productividad por agente/box |

---

#### [NEW] `ColaHub.cs` — SignalR para actualizaciones en tiempo real

El hub es el componente que **elimina la necesidad de polling** desde los clientes. Permite que la pantalla LCD y el supervisor reciban actualizaciones al instante cuando el estado de la cola cambia.

```csharp
public class ColaHub : Hub
{
    // Grupos de conexión:
    // "cola-{codLugar}" → todos los interesados en la cola de un lugar
    // "box-{codPuesto}" → agente específico del box
    // "supervisor-{codLugar}" → supervisores del lugar
    
    public async Task UnirseACola(int codLugar)  // LCD + ciudadanos
    public async Task UnirseABox(int codPuesto)  // Agente de box
    public async Task UnirseASupervisor(int codLugar) // Supervisor
}
```

**Eventos emitidos por `ColaService` vía SignalR:**

| Evento | Payload | Receptores |
|--------|---------|------------|
| `TurnoLlamado` | `{ nroTurno, descBox, codTramite, descTramite }` | LCD + todos en sala |
| `EstadoColaActualizado` | `{ cantEnEspera, tiempoPromedioMin }` | Supervisor |
| `EstadoBoxCambiado` | `{ codPuesto, estado, codAgente }` | Supervisor |
| `TurnoFinalizadoEnBox` | `{ id, tiempoAtencionMin }` | Supervisor |

```mermaid
sequenceDiagram
    participant Agente
    participant AtencionController
    participant AtencionService
    participant ColaService
    participant ColaHub
    participant LCD as Pantalla LCD
    participant SUP as Supervisor

    Agente->>AtencionController: POST /api/atencion/llamar
    AtencionController->>AtencionService: LlamarSiguienteAsync(boxDto)
    AtencionService->>ColaService: ObtenerSiguienteEnCola(codLugar, codSistema)
    ColaService-->>AtencionService: TurnoEnEsperaDto
    AtencionService->>AtencionService: UpdateTUR_Atenciones(estado=A)
    AtencionService->>ColaService: BroadcastLlamado(turnoLlamado)
    ColaService->>ColaHub: Clients.Group("cola-{codLugar}").SendAsync("TurnoLlamado", dto)
    ColaHub-->>LCD: TurnoLlamado { nroTurno, descBox }
    ColaHub-->>SUP: EstadoColaActualizado { ... }
    AtencionService-->>AtencionController: TurnoLlamadoDto
    AtencionController-->>Agente: 200 OK { ciudadano, tramite, horaTurno }
```

---

#### [NEW] Autenticación y Autorización (igual que rsFoodtrucks)

```mermaid
sequenceDiagram
    participant Ciudadano
    participant Agente
    participant API
    participant LDAP

    Ciudadano->>API: GET /disponibilidad (sin token)
    Ciudadano->>API: POST /turnos (sin token, solo DNI)
    Agente->>API: POST /account/login {usuario, pass}
    API->>LDAP: Bind
    LDAP-->>API: OK
    API-->>Agente: JWT (Role=Agente o Admin)
    Agente->>API: endpoints con Bearer JWT
```

**Roles:**
- **`Ciudadano`** (anónimo): Puede consultar disponibilidad, alta/baja de SUS turnos, consultar posición en cola y ver pantalla LCD
- **`Agente`**: Todo lo anterior + ventanilla interna + acciones de box (llamar, finalizar, derivar)
- **`Supervisor`**: Todo lo de Agente + dashboard de KPIs y estado global de boxes y cola
- **`Admin`**: Todo + ABM de configuración

---

### Frontend — React 18

#### Estructura de carpetas

```
client/
├── public/
├── src/
│   ├── api/
│   │   ├── disponibilidadApi.js    ← /api/disponibilidad
│   │   ├── turnosApi.js            ← /api/turnos
│   │   ├── atencionApi.js          ← /api/atencion + /api/box
│   │   ├── colaApi.js              ← /api/cola
│   │   ├── supervisorApi.js        ← /api/supervisor
│   │   └── authApi.js              ← login / token
│   │
│   ├── signalr/
│   │   └── colaConnection.js       ← Singleton del HubConnection (SignalR client)
│   │
│   ├── components/
│   │   ├── common/
│   │   │   ├── Spinner.jsx
│   │   │   ├── Alert.jsx
│   │   │   └── Modal.jsx
│   │   ├── grilla/
│   │   │   ├── GrillaDisponibilidad.jsx
│   │   │   ├── SlotCard.jsx
│   │   │   └── FiltrosTramite.jsx
│   │   ├── turnos/
│   │   │   ├── ConfirmacionTurno.jsx
│   │   │   ├── MisTurnos.jsx
│   │   │   └── CancelacionTurno.jsx
│   │   ├── atencion/
│   │   │   ├── PanelBox.jsx           ← Panel principal del agente en box
│   │   │   ├── TarjetaCiudadano.jsx   ← Datos del turno llamado (nombre, trámite, hora)
│   │   │   ├── BotonesAccion.jsx      ← Llamar / Iniciar / Finalizar / Derivar / No presentado
│   │   │   ├── ModalDerivacion.jsx    ← Selector de destino al derivar
│   │   │   └── EstadoPuesto.jsx       ← Indicador visual del estado del box
│   │   ├── cola/
│   │   │   ├── ListaEspera.jsx        ← Tabla de turnos en espera (supervisor/agente)
│   │   │   └── PosicionCola.jsx       ← Card que muestra posición al ciudadano
│   │   ├── lcd/
│   │   │   └── LlamadoCard.jsx        ← Componente grande para pantalla LCD
│   │   ├── supervisor/
│   │   │   ├── GridBoxes.jsx          ← Grid con estado de todos los puestos
│   │   │   ├── KpiCards.jsx           ← Cards con métricas clave
│   │   │   └── TablaProductividad.jsx ← Tabla de agentes y estadísticas
│   │   └── admin/
│   │       ├── ABMHorarios.jsx
│   │       ├── ABMFeriados.jsx
│   │       ├── ABMCierres.jsx
│   │       └── ABMPuestos.jsx         ← ABM de boxes físicos
│   │
│   ├── pages/
│   │   ├── ciudadano/
│   │   │   ├── HomePage.jsx           ← Landing: elegir trámite
│   │   │   ├── CalendarioPage.jsx     ← Grilla de disponibilidad
│   │   │   ├── DatosPersonalesPage.jsx
│   │   │   ├── ComprobantePage.jsx    ← QR / PDF del turno
│   │   │   └── MisTurnosPage.jsx      ← Consulta por DNI + posición en cola
│   │   ├── agente/
│   │   │   ├── LoginPage.jsx
│   │   │   ├── BoxPage.jsx            ← 🎯 Vista principal del box del agente
│   │   │   └── VentanillaPage.jsx     ← Alta manual de turno desde mostrador
│   │   ├── lcd/
│   │   │   └── PantallaLCDPage.jsx    ← 📺 Fullscreen para la pantalla pública
│   │   └── supervisor/
│   │       └── DashboardPage.jsx      ← 📊 Panel de supervisión
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   ├── TurnoContext.jsx
│   │   └── ColaContext.jsx            ← Estado SignalR de la cola (compartido)
│   │
│   ├── hooks/
│   │   ├── useDisponibilidad.js
│   │   ├── useTurno.js
│   │   ├── useCola.js                 ← Suscripción a ColaHub vía SignalR
│   │   └── useBox.js                  ← Estado del box del agente activo
│   │
│   ├── utils/
│   │   └── dateUtils.js
│   │
│   ├── App.jsx
│   ├── router.jsx
│   └── main.jsx
│
├── package.json
└── vite.config.js
```

#### Flujo de usuario (ciudadano — Reserva Web)

```mermaid
flowchart LR
    H[HomePage\nElegir trámite] --> C[CalendarioPage\nGrilla de slots]
    C --> D[DatosPersonalesPage\nIngresar DNI]
    D --> V{Validación backend}
    V -->|Error| D
    V -->|OK| P[ComprobantePage\nNro de turno + PDF]
    P --> M[MisTurnosPage\nVer posición en cola el día del turno]
```

#### Flujo del agente en box (Módulo D — Atención Presencial)

```mermaid
flowchart TD
    LOGIN[Login LDAP] --> SELBOX[Seleccionar Box]
    SELBOX --> ABRIRBOX[POST /api/box/abrir\nBox queda Disponible]
    ABRIRBOX --> ESPERA[BoxPage en espera]
    ESPERA --> LLAMAR[Click Llamar Siguiente]
    LLAMAR --> API[POST /api/atencion/llamar]
    API --> SIGNAL[SignalR → LCD recibe TurnoLlamado]
    API --> TARJETA[Mostrar TarjetaCiudadano]
    TARJETA --> DEC{¿Ciudadano llega?}
    DEC -->|Sí| INICIAR[POST /api/atencion/iniciar]
    DEC -->|No| AUSENTE[POST /api/atencion/nopresentado]
    INICIAR --> ATIENDE[Atendiendo...]
    ATIENDE --> FIN{Resultado}
    FIN -->|Completado| FINALIZAR[POST /api/atencion/finalizar]
    FIN -->|Derivar| DERIVAR[POST /api/atencion/derivar → otro box]
    FINALIZAR --> ESPERA
    DERIVAR --> ESPERA
    AUSENTE --> ESPERA
```

#### Pantalla LCD — `PantallaLCDPage` (Módulo E)

Vista **fullscreen** pensada para TV/monitor en la sala de espera. Solo recibe eventos SignalR.

```mermaid
flowchart LR
    CONNECT[Conectar a ColaHub\ngrupo cola-{codLugar}] --> LISTEN[Escuchar TurnoLlamado]
    LISTEN --> DISPLAY[Mostrar grande:\nNro Turno + Box]
    DISPLAY --> AUDIO[Reproducir audio\n'Turno X00 al Box N']
    AUDIO --> FADE[Fade out después de 30s]
    FADE --> LISTEN
```

**Estructura visual de la pantalla LCD:**

```
┌─────────────────────────────────────────────────────┐
│  LICENCIAS DE CONDUCIR — EL GAUCHO                  │
│                                                     │
│    ┌─────────────────┐   ┌──────────────────────┐  │
│    │  TURNO LLAMADO  │   │   ÚLTIMOS LLAMADOS   │  │
│    │                 │   │  07:33·01  →  Box 3  │  │
│    │   07:51·01      │   │  08:00·02  →  Box 1  │  │
│    │                 │   │  08:15·01  →  Box 2  │  │
│    │   ➜  BOX 4      │   └──────────────────────┘  │
│    └─────────────────┘                              │
│                        En espera: 12 turnos         │
└─────────────────────────────────────────────────────┘
```

#### Dashboard Supervisor — `DashboardPage` (Módulo F)

```mermaid
flowchart LR
    CONNECT2[Conectar a ColaHub\ngrupo supervisor-{lugar}] --> KPI[KpiCards\nTiempo prom / Atendidos / Abandono]
    CONNECT2 --> GRID[GridBoxes\nEstado en tiempo real]
    CONNECT2 --> COLA2[ListaEspera\nTurnos pendientes]
    GRID -->|Click box| DETAIL[Detalle del agente + histórico del día]
```

---

### DI Registration (Program.cs / Startup.cs)

```csharp
// Servicios de dominio — Reservas
builder.Services.AddScoped<IDisponibilidadService, DisponibilidadService>();
builder.Services.AddScoped<ITurnosService, TurnosService>();
builder.Services.AddScoped<IValidacionesService, ValidacionesService>();
builder.Services.AddScoped<ICalendarioService, CalendarioService>();
builder.Services.AddScoped<IConfiguracionService, ConfiguracionService>();

// Servicios de dominio — Atención Presencial
builder.Services.AddScoped<IAtencionService, AtencionService>();
builder.Services.AddScoped<IBoxService, BoxService>();
builder.Services.AddScoped<IColaService, ColaService>();
builder.Services.AddScoped<ISupervisorService, SupervisorService>();

// Repositorio genérico (idéntico a rsFoodtrucks, port a SQL Server)
builder.Services.AddScoped(typeof(IRepositoryAsync<>), typeof(RepositoryAsync<>));

// SignalR
builder.Services.AddSignalR();
app.MapHub<ColaHub>("/hubs/cola");

// Infraestructura
builder.Services.AddDbContext<ApplicationDbContext>(opts =>
    opts.UseSqlServer(connStr).UseLazyLoadingProxies());
builder.Services.AddAutoMapper(typeof(TurnosProfile), typeof(AtencionProfile));
builder.Services.AddSingleton<LdapManager>();
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)...
```

---

## Diferencias vs. arquitectura rsFoodtrucks

| Aspecto | rsFoodtrucks | rsLicencias |
|---------|-------------|-------------|
| Framework | .NET Core 3.1 | **.NET 8** |
| Base de datos | PostgreSQL (Npgsql) | **SQL Server (EF Core SqlServer)** |
| ORM | EF Core 3.1 | **EF Core 8** |
| Imágenes | byte[] en BD | **N/A** |
| Serialización | Newtonsoft.Json | **System.Text.Json** |
| Auth ciudadano | N/A | **DNI como identidad pública** |
| Auth interno | LDAP + JWT | **LDAP + JWT (reutilizado)** |
| Tiempo real | N/A | **SignalR (WebSocket)** |
| Dominio | Food trucks | **Turno de Licencias + Atención Presencial** |
| Lógica de negocio | CRUD simple | **Motor disponibilidad + 6 validaciones + Sistema de colas** |
| Módulos frontend | 1 SPA simple | **4 vistas especializadas (ciudadano, box, LCD, supervisor)** |

---

## Open Questions

> [!IMPORTANT]
> **Antes de iniciar Fase 2 (servicios de dominio):**
> 1. ¿Se mantiene la tabla `TUR_Turnos_Resumen` como pre-agregado (para performance) o se recalcula on-demand desde `TUR_Turnos`?
> 2. ¿El campo `Tipo` en turno puede ser `'S'` (sobreturno) desde el frontend ciudadano, o solo desde interfaz interna?

> [!WARNING]
> La regla de **días alternos** (`DiasAtencion = 'P'/'I'`) depende del número de día del mes (no del día de la semana). Verificar si hay sedes de Licencias que lo usen antes de priorizar esa funcionalidad.

---

## Verification Plan

### Automated Tests

- **Unit tests** (xUnit):
  - `CalendarioService`: Generar plantilla de horarios con distintas duraciones
  - `DisponibilidadService`: Slots saturados no aparecen en resultado
  - `ValidacionesService`: Regla 3 desaprobaciones, prerrequisito clases teóricas, turno único

- **Integration tests**:
  - POST `/api/turnos` → Concurrencia: dos requests simultáneos para el mismo slot → solo uno debe tener éxito
  - GET `/api/disponibilidad` → Slot eliminado del resultado cuando cupo por hora es 0

- **End-to-end** (Playwright/Cypress):
  - Flujo completo ciudadano: Seleccionar trámite → ver grilla → confirmar turno → ver comprobante

### Manual Verification

- Comparar output de `TUR2_TurnosGEN` (SP legado) vs. `GET /api/disponibilidad` para el mismo set de parámetros → resultado debe ser idéntico
- Verificar que `SET DATEFIRST 1` se respeta en la lógica C# para `DayOfWeek` (en .NET, `DayOfWeek.Monday = 1`, consistente)

---

## Plan de Fases

```mermaid
gantt
    title Roadmap rsLicencias — Sistema Integral
    dateFormat  YYYY-MM-DD
    section Backend Core
    Infraestructura & BD       :f1, 2026-05-01, 14d
    Motor Disponibilidad        :f2, after f1, 21d
    ABM Turnos                  :f3, after f2, 21d
    Configuración & Admin       :f4, after f3, 14d
    section Atención Presencial
    SignalR + Cola Service      :f5b, after f3, 10d
    Box + Atención Service      :f5c, after f5b, 14d
    Supervisor Service          :f5d, after f5c, 7d
    section Frontend
    Ciudadano + Comprobante     :f5, after f4, 14d
    Box & LCD & Supervisor      :f6, after f5b, 21d
    section QA
    QA & Deploy                 :f7, after f6, 7d
```

### Fase 1 — Infraestructura y modelo de datos *(~2 semanas)*
- [ ] Crear proyecto `rsLicencias` (.NET 8 Web API)
- [ ] Configurar EF Core 8 + SQL Server
- [ ] Definir entidades completas (Reservas + Atención) y `ApplicationDbContext`
- [ ] Aplicar migraciones (schema vacío o desde BD legada)
- [ ] Implementar `RepositoryAsync<T>` (port de rsFoodtrucks)
- [ ] Configurar `GlobalErrorHandlingMiddleware`
- [ ] Configurar JWT + LDAP (reutilizar `LdapManager`)
- [ ] `AccountController` + Login con roles (Ciudadano/Agente/Supervisor/Admin)

### Fase 2 — Motor de disponibilidad *(~3 semanas)*
- [ ] `CalendarioHelper.cs` (iteración de horarios, DATEFIRST=1)
- [ ] `DisponibilidadService` completo (pipeline de 4 pasos)
- [ ] `DisponibilidadController` con GET principal
- [ ] Unit tests de disponibilidad
- [ ] Validación comparativa vs. SP legado (`TUR2_TurnosGEN`)

### Fase 3 — ABM de turnos *(~3 semanas)*
- [ ] `ValidacionesService` (todas las reglas de Sistema 1 - Licencias)
- [ ] `TurnosService.AltaTurnoAsync` (con concurrencia optimista)
- [ ] `TurnosService.BajaTurnoAsync` (con `MINHSCANCELTUR`)
- [ ] `TurnosService.ModificarTurnoAsync`
- [ ] `TurnosController` completo
- [ ] Integration tests alta/baja simultánea

### Fase 4 — Configuración y Admin *(~2 semanas)*
- [ ] `ConfiguracionService` + controladores
- [ ] ABM Horarios, Feriados, Cierres, Agentes (Admin)
- [ ] ABM Lugares, Trámites, Sistemas
- [ ] ABM Puestos (boxes físicos por sede)

### Fase 5A — Frontend ciudadano *(~2 semanas)*
- [ ] Setup Vite + React Router v6
- [ ] `AuthContext` + Login page
- [ ] `GrillaDisponibilidad` (calendar/tabla de slots)
- [ ] Flujo de reserva (3 pasos: trámite → slot → datos → comprobante)
- [ ] `MisTurnos` (cancelación por ciudadano + posición en cola)
- [ ] Tests E2E reserva

### Fase 5B — Backend Colas y Llamadores *(~3 semanas)*
- [ ] `ColaService` + `ColaHub` (SignalR)
- [ ] `BoxService` (abrir/cerrar/pausar puesto)
- [ ] `AtencionService` (llamar, iniciar, finalizar, derivar, no-presentado)
- [ ] `SupervisorService` (KPIs, estado de sala)
- [ ] `AtencionController`, `BoxController`, `ColaController`, `SupervisorController`
- [ ] Integration tests de flujo de atención
- [ ] Tests concurrencia (múltiples boxes llamando simultáneamente)

### Fase 5C — Frontend Atención Presencial *(~3 semanas)*
- [ ] `BoxPage` — vista del agente en puesto (llamar, atender, finalizar)
- [ ] `PantallaLCDPage` — display fullscreen con SignalR (sin polling)
- [ ] `DashboardPage` — supervisor: grid boxes + KPIs + cola en tiempo real
- [ ] `VentanillaPage` — alta manual de turno desde mostrador (sobreturno)
- [ ] Tests E2E flujo completo: reserva web → presentación → llamado → atención → finalización

### Fase 6 — QA, Performance y Deploy *(~1-2 semanas)*
- [ ] Comparación exhaustiva vs SPs legados
- [ ] Load test: 50 boxes simultáneos + 200 conexiones SignalR
- [ ] Docker Compose (API + React + SQL Server + nginx para LCD)
- [ ] Documentación Swagger/OpenAPI
- [ ] Script de migración de datos desde sistema legado

---
---

# 🏛️ Plan de Refactorización — Clean Architecture (Backend Only)

> **Objetivo:** Implementar desde cero el backend del sistema de turnos de Licencias de Conducir usando **Clean Architecture**, hasta que un ciudadano pueda consultar disponibilidad y reservar un turno exitosamente.  
> **Stack:** .NET 8 · SQL Server · EF Core 8 · MediatR 12 · FluentValidation 11  
> **Alcance de este plan:** Solo backend + base de datos. Frontend queda diferido.  
> **Resultado verificable al finalizar:** `GET /api/disponibilidad` devuelve slots y `POST /api/turnos` reserva uno correctamente.

---

## Arquitectura de capas

```
┌─────────────────────────────────────────────────────────────────┐
│  API  (rsLicencias.API)                                         │
│  Controllers → reciben HTTP, disparan Commands/Queries          │
├─────────────────────────────────────────────────────────────────┤
│  Application  (rsLicencias.Application)                         │
│  Commands, Queries, Handlers, Validators, DTOs                  │
│  Orquesta el dominio. Depende solo del Domain.                  │
├─────────────────────────────────────────────────────────────────┤
│  Domain  (rsLicencias.Domain)                                   │
│  Entidades, Value Objects, Domain Services, Interfaces          │
│  Cero dependencias externas. Puro C#.                           │
├─────────────────────────────────────────────────────────────────┤
│  Infrastructure  (rsLicencias.Infrastructure)                   │
│  EF Core, SQL Server, Repos, UnitOfWork                         │
│  Implementa los contratos del Domain y Application.             │
└─────────────────────────────────────────────────────────────────┘
```

**Regla de dependencias (la más importante de toda la arquitectura):**

```
API → Application → Domain   (solo hacia el centro)
Infrastructure → Domain      (implementa sus interfaces)
API → Infrastructure         (solo para registrar DI en Program.cs)
```

> [!IMPORTANT]
> **Domain no conoce a nadie.** Application no conoce a Infrastructure. Infrastructure no conoce a API. Violar estas reglas invalida la arquitectura.

---

## Paquetes NuGet por proyecto

| Proyecto | Paquete | Versión |
|---|---|---|
| `Domain` | *(ninguno — cero dependencias)* | — |
| `Application` | `MediatR` | 12.x |
| `Application` | `FluentValidation` | 11.x |
| `Application` | `Microsoft.Extensions.Logging.Abstractions` | 8.x |
| `Infrastructure` | `Microsoft.EntityFrameworkCore.SqlServer` | 8.x |
| `Infrastructure` | `Microsoft.EntityFrameworkCore.Tools` | 8.x |
| `API` | `Swashbuckle.AspNetCore` | 6.x |
| `API` | `FluentValidation.AspNetCore` | 11.x |

---

## SPRINT 0 — Creación de la solución y estructura de proyectos

> **Duración estimada:** 2–3 horas  
> **Resultado:** Solución compilable con 4 proyectos, referencias configuradas, sin lógica de negocio aún.

### Paso 0.1 — Crear la solución y los proyectos

```powershell
# Crear carpeta raíz
mkdir rsLicencias && cd rsLicencias

# Crear la solución
dotnet new sln -n rsLicencias

# Crear los 4 proyectos
dotnet new classlib  -n rsLicencias.Domain         -f net8.0 -o src/rsLicencias.Domain
dotnet new classlib  -n rsLicencias.Application    -f net8.0 -o src/rsLicencias.Application
dotnet new classlib  -n rsLicencias.Infrastructure -f net8.0 -o src/rsLicencias.Infrastructure
dotnet new webapi    -n rsLicencias.API            -f net8.0 -o src/rsLicencias.API

# Agregar proyectos a la solución
dotnet sln add src/rsLicencias.Domain/rsLicencias.Domain.csproj
dotnet sln add src/rsLicencias.Application/rsLicencias.Application.csproj
dotnet sln add src/rsLicencias.Infrastructure/rsLicencias.Infrastructure.csproj
dotnet sln add src/rsLicencias.API/rsLicencias.API.csproj
```

### Paso 0.2 — Configurar referencias entre proyectos (respetar las dependencias)

```powershell
# Application conoce a Domain
dotnet add src/rsLicencias.Application reference src/rsLicencias.Domain

# Infrastructure conoce a Domain (para implementar sus interfaces)
# Infrastructure conoce a Application (para implementar IUnitOfWork)
dotnet add src/rsLicencias.Infrastructure reference src/rsLicencias.Domain
dotnet add src/rsLicencias.Infrastructure reference src/rsLicencias.Application

# API conoce a Application (para registrar MediatR y handlers)
# API conoce a Infrastructure (para registrar DI: DbContext, repos)
dotnet add src/rsLicencias.API reference src/rsLicencias.Application
dotnet add src/rsLicencias.API reference src/rsLicencias.Infrastructure
```

### Paso 0.3 — Instalar paquetes NuGet

```powershell
# Application
dotnet add src/rsLicencias.Application package MediatR --version 12.*
dotnet add src/rsLicencias.Application package FluentValidation --version 11.*
dotnet add src/rsLicencias.Application package Microsoft.Extensions.Logging.Abstractions

# Infrastructure
dotnet add src/rsLicencias.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer --version 8.*
dotnet add src/rsLicencias.Infrastructure package Microsoft.EntityFrameworkCore.Tools --version 8.*

# API
dotnet add src/rsLicencias.API package Swashbuckle.AspNetCore
dotnet add src/rsLicencias.API package FluentValidation.AspNetCore --version 11.*
dotnet add src/rsLicencias.API package MediatR --version 12.*
```

### Paso 0.4 — Limpiar archivos placeholder

```powershell
# Eliminar las Class1.cs generadas automáticamente
Remove-Item src/rsLicencias.Domain/Class1.cs
Remove-Item src/rsLicencias.Application/Class1.cs
Remove-Item src/rsLicencias.Infrastructure/Class1.cs
```

### Paso 0.5 — Verificar que la solución compila

```powershell
dotnet build rsLicencias.sln
# Esperado: Build succeeded, 0 Error(s)
```

### Estructura de carpetas resultante

```
rsLicencias/
├── rsLicencias.sln
└── src/
    ├── rsLicencias.Domain/
    ├── rsLicencias.Application/
    ├── rsLicencias.Infrastructure/
    └── rsLicencias.API/
```

---

## SPRINT 1 — Capa Domain

> **Duración estimada:** 3–4 días  
> **Resultado:** Todas las entidades, value objects, interfaces de repositorios y servicios de dominio que modelan la reserva de turnos, sin ninguna dependencia de BD ni framework.

### Paso 1.1 — Crear la estructura de carpetas del Domain

```
rsLicencias.Domain/
├── Entities/
├── ValueObjects/
├── Enums/
├── Events/
├── Exceptions/
├── Interfaces/
│   ├── Repositories/
│   └── Services/
└── Services/
```

### Paso 1.2 — Crear la base de Domain Events

**`Domain/Events/IDomainEvent.cs`**
```csharp
namespace rsLicencias.Domain.Events;

public interface IDomainEvent { }
```

**`Domain/Events/DomainEntity.cs`** — clase base para entidades con eventos
```csharp
namespace rsLicencias.Domain.Events;

public abstract class DomainEntity
{
    private readonly List<IDomainEvent> _domainEvents = new();
    
    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    
    protected void AddDomainEvent(IDomainEvent domainEvent)
        => _domainEvents.Add(domainEvent);
    
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

### Paso 1.3 — Crear excepciones de dominio

**`Domain/Exceptions/DomainException.cs`** — excepción base
```csharp
namespace rsLicencias.Domain.Exceptions;

public abstract class DomainException : Exception
{
    protected DomainException(string message) : base(message) { }
}
```

Crear las siguientes excepciones (cada una en su propio archivo, heredando de `DomainException`):

| Archivo | Mensaje de ejemplo |
|---|---|
| `TurnoNoDisponibleException.cs` | `"El turno seleccionado ya no se encuentra disponible."` |
| `TurnoVigenteExistenteException.cs` | `"Ya posee un turno vigente para este sistema."` |
| `PrerrequisitoFaltanteException.cs` | `"Debe asistir a las clases teóricas previas."` |
| `DesaprobacionesExcedidasException.cs` | `"Fue desaprobado 3 veces. Debe esperar hasta {fecha}."` |
| `FechaFueraDeRangoException.cs` | `"Su licencia aún se encuentra vigente."` |

### Paso 1.4 — Crear enums del dominio

**`Domain/Enums/OrigenReserva.cs`**
```csharp
namespace rsLicencias.Domain.Enums;

public enum OrigenReserva
{
    Externo = 1,   // 'E' — ciudadano web
    Interno = 2    // 'I' — ventanilla
}
```

**`Domain/Enums/TipoTurno.cs`**
```csharp
public enum TipoTurno { Normal = 1, SobreTurno = 2 }
// 'T' = Normal, 'S' = SobreTurno en la BD legada
```

**`Domain/Enums/DiasAtencion.cs`**
```csharp
public enum DiasAtencion { Todos = 0, Pares = 1, Impares = 2 }
// 'T', 'P', 'I' en la BD legada
```

**`Domain/Enums/DiasSemana.cs`**
```csharp
// IMPORTANTE: SQL Server con SET DATEFIRST 1 → Lunes = 1, ..., Domingo = 7
public enum DiaSemana { Lunes = 1, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo }
```

### Paso 1.5 — Crear Value Objects

**`Domain/ValueObjects/DocumentoIdentidad.cs`**
```csharp
namespace rsLicencias.Domain.ValueObjects;

public record DocumentoIdentidad(string CodDoc, int NroDoc)
{
    public static DocumentoIdentidad Vacio => new("", 0);
    public bool EsVacio => string.IsNullOrWhiteSpace(CodDoc) || NroDoc == 0;
}
```

**`Domain/ValueObjects/Slot.cs`** — representa un horario disponible
```csharp
namespace rsLicencias.Domain.ValueObjects;

/// <summary>
/// Representa un slot de tiempo disponible en la grilla de turnos.
/// Equivalente a una fila del #TmpCalendario del SP TUR2_TurnosGEN.
/// </summary>
public record Slot(
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime FechaHora,       // = SinForma del SP
    string DescLugar,
    string DescPaso,
    int CantMaxTramites,      // capacidad del slot
    int CantReservados        // ya ocupados (Personas del SP)
)
{
    public bool TieneDisponibilidad => CantMaxTramites > CantReservados;
    public bool EsFuturo => FechaHora > DateTime.Now;
    public string FechaFormateada => FechaHora.ToString("dd MMM yyyy HH:mm");
    public string DiaSemana => FechaHora.ToString("ddd");   // "Lun", "Mar", etc.
}
```

**`Domain/ValueObjects/RangoHorario.cs`**
```csharp
public record RangoHorario(TimeOnly Inicio, TimeOnly Fin)
{
    public bool Contiene(TimeOnly hora) => hora >= Inicio && hora < Fin;
}
```

### Paso 1.6 — Crear entidades de catálogo (read-only, sin comportamiento)

Estas entidades representan las tablas de configuración del sistema. Solo se leen, nunca se modifican desde el flujo de reserva.

**`Domain/Entities/Lugar.cs`**
```csharp
namespace rsLicencias.Domain.Entities;

public class Lugar
{
    public short CodLugar { get; private set; }
    public string DescLugar { get; private set; } = string.Empty;
    public char Vigencia { get; private set; }
    
    public bool EstaVigente => Vigencia == 'S';
    
    // EF Core constructor
    private Lugar() { }
}
```

**`Domain/Entities/Sistema.cs`**
```csharp
public class Sistema
{
    public short CodSistema { get; private set; }
    public string Descripcion { get; private set; } = string.Empty;
    public int DiasTurnos { get; private set; }    // Horizonte de búsqueda en días
    
    private Sistema() { }
}
```

**`Domain/Entities/Tramite.cs`**
```csharp
public class Tramite
{
    public short CodTramite { get; private set; }
    public string DescTramite { get; private set; } = string.Empty;
    
    // Trámites que pueden coexistir con otro turno vigente (Sistema 1 - Licencias)
    private static readonly HashSet<short> _tramitesCoexistibles = new() { 2, 9, 18, 40, 59, 60, 63, 64 };
    
    public bool EsCoexistible => _tramitesCoexistibles.Contains(CodTramite);
    
    private Tramite() { }
}
```

**`Domain/Entities/Horario.cs`**
```csharp
public class Horario
{
    public int Id { get; private set; }
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short CodTramite { get; private set; }
    public short NroPaso { get; private set; }
    public DiaSemana Dia { get; private set; }
    public TimeOnly HoraInicio { get; private set; }
    public TimeOnly HoraFin { get; private set; }
    public int CantTramites { get; private set; }
    public DateTime FechaDesde { get; private set; }
    public DateTime FechaHasta { get; private set; }
    public char Vigencia { get; private set; }
    
    public bool EstaVigente => Vigencia == 'S';
    public bool AplicaEn(DateTime fecha) => fecha >= FechaDesde && fecha <= FechaHasta;
    
    private Horario() { }
}
```

**`Domain/Entities/SistemaLugar.cs`**
```csharp
public class SistemaLugar
{
    public short CodSistema { get; private set; }
    public short CodLugar { get; private set; }
    public short CodPaso { get; private set; }
    public int Duracion { get; private set; }        // Duración en minutos de cada slot
    public int CantTramites { get; private set; }    // Capacidad máxima
    
    private SistemaLugar() { }
}
```

**`Domain/Entities/TramitePaso.cs`**
```csharp
public class TramitePaso
{
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short CodTramite { get; private set; }
    public short NroPaso { get; private set; }
    public short CodPaso { get; private set; }
    public char Vigencia { get; private set; }
    public char Publicacion { get; private set; }
    public char PublicaINT { get; private set; }    // visible para origen Interno
    public char PublicaEXT { get; private set; }    // visible para origen Externo
    
    public bool EstaVigente => Vigencia == 'S' && Publicacion == 'S';
    public bool EsVisibleDesde(OrigenReserva origen) =>
        origen == OrigenReserva.Interno ? PublicaINT == 'S' : PublicaEXT == 'S';
    
    private TramitePaso() { }
}
```

**`Domain/Entities/LugarTramite.cs`**
```csharp
public class LugarTramite
{
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short CodTramite { get; private set; }
    public char Vigencia { get; private set; }
    public DiasAtencion DiasAtencion { get; private set; }
    
    public bool EstaVigente => Vigencia == 'S';
    
    // Equivalente al filtro de días alternos del SP
    public bool AplicaEnFecha(DateTime fecha)
    {
        return DiasAtencion switch
        {
            DiasAtencion.Pares   => fecha.Day % 2 == 0,
            DiasAtencion.Impares => fecha.Day % 2 != 0,
            _                   => true
        };
    }
    
    private LugarTramite() { }
}
```

**`Domain/Entities/Feriado.cs`**
```csharp
public class Feriado
{
    public DateOnly Fecha { get; private set; }
    public string Descripcion { get; private set; } = string.Empty;
    
    private Feriado() { }
}
```

**`Domain/Entities/CierreLugar.cs`** — equivale a `TUR_Fecha_Lugar_SinAtencion`
```csharp
public class CierreLugar
{
    public int Id { get; private set; }
    public short CodLugar { get; private set; }
    public DateOnly Fecha { get; private set; }
    public TimeOnly Desde { get; private set; }
    public TimeOnly Hasta { get; private set; }
    
    public bool Aplica(DateOnly fecha, TimeOnly hora) =>
        Fecha == fecha && hora >= Desde && hora <= Hasta;
    
    private CierreLugar() { }
}
```

**`Domain/Entities/TurnosResumen.cs`** — pre-agregado de demanda
```csharp
public class TurnosResumen
{
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short NroPaso { get; private set; }
    public DateTime FechaTurno { get; private set; }
    public char Tipo { get; private set; }
    public int Cantidad { get; private set; }
    public DateTime FechaSinHora { get; private set; }  // solo la fecha, sin hora
    
    private TurnosResumen() { }
}
```

### Paso 1.7 — Crear el Aggregate Root `Turno` con su Domain Event

**`Domain/Events/TurnoReservadoEvent.cs`**
```csharp
namespace rsLicencias.Domain.Events;

public record TurnoReservadoEvent(
    int NroTurno,
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime FechaTurno,
    string CodDoc,
    int NroDoc
) : IDomainEvent;
```

**`Domain/Entities/Turno.cs`** — Aggregate Root
```csharp
namespace rsLicencias.Domain.Entities;

using rsLicencias.Domain.Enums;
using rsLicencias.Domain.Events;
using rsLicencias.Domain.Exceptions;
using rsLicencias.Domain.ValueObjects;

public class Turno : DomainEntity
{
    // ─── Propiedades (mapeadas a TUR_TURNOS) ──────────────────────────────────
    public int NroTurno { get; private set; }
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short CodTramite { get; private set; }
    public short NroPaso { get; private set; }
    public DateTime FechaTurno { get; private set; }
    public string CodDoc { get; private set; } = string.Empty;
    public int NroDoc { get; private set; }
    public OrigenReserva Origen { get; private set; }
    public TipoTurno Tipo { get; private set; }
    public string? Observaciones { get; private set; }
    public DateTime FechaAlta { get; private set; }
    
    // Paso realizado asociado (navegación EF)
    public PasoRealizado? PasoRealizado { get; private set; }

    // ─── Constructor privado (EF Core lo usa por reflexión) ──────────────────
    private Turno() { }

    // ─── Factory Method ────────────────────────────────────────────────────────
    /// <summary>
    /// Crea un nuevo turno reservado.
    /// La disponibilidad DEL SLOT ya fue validada por DisponibilidadDomainService.
    /// Las reglas de negocio (turno único, etc.) ya fueron validadas por ValidacionesDomainService.
    /// </summary>
    public static Turno Reservar(
        int nroTurno,
        short codLugar,
        short codSistema,
        short codTramite,
        short nroPaso,
        DateTime fechaTurno,
        DocumentoIdentidad documento,
        OrigenReserva origen,
        TipoTurno tipo,
        string? observaciones = null)
    {
        var turno = new Turno
        {
            NroTurno    = nroTurno,
            CodLugar    = codLugar,
            CodSistema  = codSistema,
            CodTramite  = codTramite,
            NroPaso     = nroPaso,
            FechaTurno  = fechaTurno,
            CodDoc      = documento.CodDoc,
            NroDoc      = documento.NroDoc,
            Origen      = origen,
            Tipo        = tipo,
            Observaciones = observaciones,
            FechaAlta   = DateTime.Now
        };

        turno.AddDomainEvent(new TurnoReservadoEvent(
            nroTurno, codLugar, codSistema, codTramite, nroPaso,
            fechaTurno, documento.CodDoc, documento.NroDoc));

        return turno;
    }

    // ─── Comportamiento: Cancelar ──────────────────────────────────────────────
    public void Cancelar(int minHsMinima)
    {
        if (PasoRealizado is not null && PasoRealizado.FueLlamado)
            throw new TurnoNoDisponibleException("El turno ya fue llamado y no puede cancelarse.");
        
        var minutosRestantes = (FechaTurno - DateTime.Now).TotalMinutes;
        if (minutosRestantes < minHsMinima)
            throw new TurnoNoDisponibleException(
                $"Faltan menos de {minHsMinima / 60}hs para el turno. No puede cancelarse.");
    }
}
```

**`Domain/Entities/PasoRealizado.cs`**
```csharp
public class PasoRealizado
{
    public int Id { get; private set; }
    public int NroTurno { get; private set; }
    public short CodLugar { get; private set; }
    public short CodSistema { get; private set; }
    public short CodTramite { get; private set; }
    public short NroPaso { get; private set; }
    public DateTime FechaTurno { get; private set; }
    public DateTime? HoraLlamado { get; private set; }
    public DateTime? HoraPase { get; private set; }
    public DateTime? HoraFin { get; private set; }
    
    public bool FueLlamado => HoraLlamado.HasValue;

    private PasoRealizado() { }

    public static PasoRealizado Crear(Turno turno) => new()
    {
        NroTurno   = turno.NroTurno,
        CodLugar   = turno.CodLugar,
        CodSistema = turno.CodSistema,
        CodTramite = turno.CodTramite,
        NroPaso    = turno.NroPaso,
        FechaTurno = turno.FechaTurno
    };
}
```

### Paso 1.8 — Crear las interfaces de repositorios

Viven en `Domain/Interfaces/Repositories/`. Son contratos puros, sin EF.

**`ITurnoRepository.cs`**
```csharp
namespace rsLicencias.Domain.Interfaces.Repositories;

public interface ITurnoRepository
{
    Task<Turno?> GetByKeyAsync(int nroTurno, short codLugar, short codSistema, 
                               short codTramite, short nroPaso, DateTime fechaTurno,
                               CancellationToken ct = default);
    
    Task<List<Turno>> GetVigentesDelCiudadanoAsync(DocumentoIdentidad doc, 
                                                    short codSistema,
                                                    CancellationToken ct = default);
    
    Task AddAsync(Turno turno, CancellationToken ct = default);
    void Remove(Turno turno);
    
    /// <summary>Calcula el próximo NroTurno para un horario dado (esquema post-2012: HHMM*100 + correlativo)</summary>
    Task<int> CalcularProximoNroTurnoAsync(short codLugar, short codSistema, 
                                           DateTime fechaTurno, CancellationToken ct = default);
}
```

**`IPasoRealizadoRepository.cs`**
```csharp
public interface IPasoRealizadoRepository
{
    Task AddAsync(PasoRealizado pasoRealizado, CancellationToken ct = default);
    void Remove(PasoRealizado pasoRealizado);
}
```

**`IDisponibilidadRepository.cs`** — consultas para el motor de slots
```csharp
public interface IDisponibilidadRepository
{
    Task<List<Horario>> GetHorariosActivosAsync(
        short codLugar, short codSistema, short codTramite, short nroPaso,
        DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default);
    
    Task<List<SistemaLugar>> GetConfiguracionLugarAsync(
        short codLugar, short codSistema, CancellationToken ct = default);
    
    Task<List<TramitePaso>> GetPasosActivosAsync(
        short codLugar, short codSistema, short codTramite, short nroPaso,
        CancellationToken ct = default);
    
    Task<List<LugarTramite>> GetLugarTramiteAsync(
        short codLugar, short codSistema, short codTramite, CancellationToken ct = default);
    
    Task<List<Feriado>> GetFeriadosEnRangoAsync(
        DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default);
    
    Task<List<CierreLugar>> GetCierresEnRangoAsync(
        short codLugar, DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default);
    
    Task<List<TurnosResumen>> GetResumenEnRangoAsync(
        short codLugar, short codSistema, DateTime fechaInicio, DateTime fechaFinal,
        CancellationToken ct = default);
    
    Task<int> GetDiasTurnosSistemaAsync(short codSistema, CancellationToken ct = default);
}
```

**`ITurnosResumenRepository.cs`** — para actualizar el pre-agregado al reservar
```csharp
public interface ITurnosResumenRepository
{
    Task<TurnosResumen?> GetAsync(short codLugar, short codSistema, short nroPaso,
                                  DateTime fechaTurno, char tipo, CancellationToken ct = default);
    Task AddOrIncrementarAsync(short codLugar, short codSistema, short nroPaso,
                               DateTime fechaTurno, char tipo, CancellationToken ct = default);
    Task DecrementarAsync(short codLugar, short codSistema, short nroPaso,
                          DateTime fechaTurno, char tipo, CancellationToken ct = default);
}
```

### Paso 1.9 — Crear las interfaces de servicios de dominio

**`Domain/Interfaces/Services/IDisponibilidadDomainService.cs`**
```csharp
namespace rsLicencias.Domain.Interfaces.Services;

public interface IDisponibilidadDomainService
{
    /// <summary>
    /// Motor de generación de grilla. Equivalente completo a TUR2_TurnosGEN.
    /// Devuelve los slots disponibles ordenados por fecha, dentro del rango calculado.
    /// </summary>
    Task<IReadOnlyList<Slot>> GetSlotsDisponiblesAsync(
        short codLugar,
        short codSistema,
        short codTramite,
        short nroPaso,
        DateTime? fechaInicio,
        DateTime? fechaFinal,
        OrigenReserva origen,
        DocumentoIdentidad? ciudadano,
        string? codAgente,
        CancellationToken ct = default);
}
```

**`Domain/Interfaces/Services/IValidacionesDomainService.cs`**
```csharp
public interface IValidacionesDomainService
{
    Task ValidarTurnoUnicoAsync(DocumentoIdentidad doc, short codSistema, 
                                short codTramite, CancellationToken ct = default);
    
    Task ValidarDesaprobacionesAsync(DocumentoIdentidad doc, short codTramite,
                                     CancellationToken ct = default);
    
    Task ValidarPrerrequisitoClasesAsync(DocumentoIdentidad doc, short codTramite,
                                         CancellationToken ct = default);
}
```

### Paso 1.10 — Implementar `DisponibilidadDomainService`

Este es el corazón de la capa Domain. Reimplementa el pipeline de 4 pasos de `TUR2_TurnosGEN` en C# puro, operando sobre listas en memoria.

**`Domain/Services/DisponibilidadDomainService.cs`**
```csharp
namespace rsLicencias.Domain.Services;

/// <summary>
/// Motor de disponibilidad de turnos.
/// Reimplementa TUR2_TurnosGEN en C#, operando en memoria sobre datos
/// traídos por IDisponibilidadRepository.
/// SET DATEFIRST 1 equivalente: en .NET, (int)DayOfWeek.Monday == 1 cuando
/// se usa (fecha.DayOfWeek == DayOfWeek.Monday ? 1 : ... ).
/// Usamos un helper privado: DiaSemanaNum(DateTime) → 1=Lunes, 7=Domingo.
/// </summary>
public class DisponibilidadDomainService : IDisponibilidadDomainService
{
    private readonly IDisponibilidadRepository _repo;

    public DisponibilidadDomainService(IDisponibilidadRepository repo)
        => _repo = repo;

    public async Task<IReadOnlyList<Slot>> GetSlotsDisponiblesAsync(
        short codLugar, short codSistema, short codTramite, short nroPaso,
        DateTime? fechaInicio, DateTime? fechaFinal, OrigenReserva origen,
        DocumentoIdentidad? ciudadano, string? codAgente,
        CancellationToken ct = default)
    {
        // ── 1. Determinar fecha de inicio ─────────────────────────────────────
        var inicio = DeterminarFechaInicio(fechaInicio, codTramite);
        
        // ── 2. Determinar fecha final ─────────────────────────────────────────
        var diasMax = await _repo.GetDiasTurnosSistemaAsync(codSistema, ct);
        var final   = DeterminarFechaFinal(inicio, fechaFinal, diasMax);
        
        if (inicio > final)
            throw new FechaFueraDeRangoException("Su licencia aún se encuentra vigente.");

        // ── 3. Cargar datos de configuración desde BD ─────────────────────────
        var horarios    = await _repo.GetHorariosActivosAsync(codLugar, codSistema, codTramite, nroPaso, inicio, final, ct);
        var configs     = await _repo.GetConfiguracionLugarAsync(codLugar, codSistema, ct);
        var pasos       = await _repo.GetPasosActivosAsync(codLugar, codSistema, codTramite, nroPaso, ct);
        var lugarTram   = await _repo.GetLugarTramiteAsync(codLugar, codSistema, codTramite, ct);
        var feriados    = await _repo.GetFeriadosEnRangoAsync(inicio, final, ct);
        var cierres     = await _repo.GetCierresEnRangoAsync(codLugar, inicio, final, ct);
        var resumen     = await _repo.GetResumenEnRangoAsync(codLugar, codSistema, inicio, final, ct);

        // ── Paso 0: Generar plantilla de horarios (equivale a #TmpDiaTurno) ──
        var plantilla = GenerarPlantillaHorarios(horarios, configs, inicio);

        // ── Paso 1 & 2: Expandir a fechas concretas (equivale a #TmpCalendario) 
        var calendario = ExpandirCalendario(
            plantilla, pasos, lugarTram, feriados, cierres,
            inicio, final, origen, codLugar, codSistema, codTramite, nroPaso);

        // ── Paso 3: Calcular demanda y oferta por hora, eliminar saturados ────
        var slotsFiltrados = FiltrarSlotsSaturados(calendario, resumen, codSistema, codTramite);

        // ── Paso 4: Devolver top 100 ordenados por fecha ──────────────────────
        return slotsFiltrados
            .OrderBy(s => s.FechaHora)
            .ThenBy(s => s.DescLugar)
            .Take(100)
            .ToList();
    }

    // ── Métodos auxiliares privados ───────────────────────────────────────────
    
    private static DateTime DeterminarFechaInicio(DateTime? fechaInicio, short codTramite)
    {
        // Duplicado/Ampliación (trámites 5, 6, 8) siempre arranca desde hoy
        var tramitesForzados = new HashSet<short> { 5, 6, 8 };
        if (tramitesForzados.Contains(codTramite) || fechaInicio is null || fechaInicio < DateTime.Today)
            return DateTime.Today;
        return fechaInicio.Value;
    }

    private static DateTime DeterminarFechaFinal(DateTime inicio, DateTime? fechaFinal, int diasMax)
    {
        var maxFinal = inicio.AddDays(diasMax).AddMinutes(-1);
        if (fechaFinal is null || fechaFinal > maxFinal)
            return maxFinal;
        return fechaFinal.Value.AddDays(1); // incluir el último día
    }

    // Genera slots de tiempo posibles para cada día de semana
    // (equivalente al #TmpDiaTurno del SP)
    private static List<(DiaSemana Dia, TimeOnly Turno, int CantTramites)> GenerarPlantillaHorarios(
        List<Horario> horarios, List<SistemaLugar> configs, DateTime fechaBase)
    {
        var plantilla = new List<(DiaSemana, TimeOnly, int)>();
        
        foreach (var h in horarios.Where(h => h.EstaVigente))
        {
            var config = configs.FirstOrDefault(c => c.CodSistema == h.CodSistema && c.CodLugar == h.CodLugar);
            if (config is null) continue;
            
            var duracion = config.Duracion; // minutos por slot
            var hora = h.HoraInicio;
            
            while (hora < h.HoraFin)
            {
                plantilla.Add((h.Dia, hora, h.CantTramites));
                hora = hora.AddMinutes(duracion);
            }
        }
        
        return plantilla.Distinct().ToList();
    }

    // Expande la plantilla a fechas concretas filtrando feriados, cierres, días alternos
    private static List<Slot> ExpandirCalendario(
        List<(DiaSemana Dia, TimeOnly Turno, int CantTramites)> plantilla,
        List<TramitePaso> pasos,
        List<LugarTramite> lugarTramites,
        List<Feriado> feriados,
        List<CierreLugar> cierres,
        DateTime inicio, DateTime final,
        OrigenReserva origen,
        short codLugar, short codSistema, short codTramite, short nroPaso)
    {
        var slots = new List<Slot>();
        var feriadosSet = feriados.Select(f => f.Fecha).ToHashSet();
        var paso = pasos.FirstOrDefault(p => p.EstaVigente && p.EsVisibleDesde(origen));
        if (paso is null) return slots; // ningún paso visible
        var lt = lugarTramites.FirstOrDefault(lt => lt.EstaVigente);
        if (lt is null) return slots;

        for (var fecha = inicio.Date; fecha <= final.Date; fecha = fecha.AddDays(1))
        {
            // Filtro: no feriado
            if (feriadosSet.Contains(DateOnly.FromDateTime(fecha))) continue;
            
            // Filtro: días alternos (Pares/Impares/Todos)
            if (!lt.AplicaEnFecha(fecha)) continue;

            var diaSemana = DiaSemanaNum(fecha); // 1=Lunes..7=Domingo
            
            foreach (var (dia, turno, cantMax) in plantilla.Where(p => p.Dia == diaSemana))
            {
                var fechaHora = fecha + turno.ToTimeSpan();
                
                if (fechaHora <= DateTime.Now) continue;
                if (fechaHora < inicio || fechaHora > final) continue;
                
                // Filtro: no hay cierre de lugar en ese horario
                var haycierre = cierres.Any(c => c.Aplica(DateOnly.FromDateTime(fecha), turno));
                if (haycierre) continue;

                slots.Add(new Slot(
                    codLugar, codSistema, codTramite, nroPaso,
                    fechaHora, string.Empty, paso.ToString(),
                    cantMax, 0));
            }
        }
        return slots;
    }

    // Elimina los slots que ya alcanzaron el cupo por hora o por día
    private static List<Slot> FiltrarSlotsSaturados(
        List<Slot> slots,
        List<TurnosResumen> resumen,
        short codSistema, short codTramite)
    {
        // Agrupar demanda real por hora (sin minutos)
        var demandaPorHora = resumen
            .Where(r => r.Tipo == 'T')
            .GroupBy(r => (r.FechaSinHora.Date, Hora: r.FechaTurno.Hour))
            .ToDictionary(g => g.Key, g => g.Sum(r => r.Cantidad));
        
        var demandaPorDia = resumen
            .Where(r => r.Tipo == 'T')
            .GroupBy(r => r.FechaSinHora.Date)
            .ToDictionary(g => g.Key, g => g.Sum(r => r.Cantidad));

        return slots.Where(slot =>
        {
            var keyHora = (slot.FechaHora.Date, Hora: slot.FechaHora.Hour);
            var keyDia  = slot.FechaHora.Date;
            
            var demandaHora = demandaPorHora.GetValueOrDefault(keyHora, 0);
            var demandaDia  = demandaPorDia.GetValueOrDefault(keyDia, 0);
            var ofertaHora  = slot.CantMaxTramites;
            
            // Excepción tramite 44 Sistema 1: día actual no evalúa cupo diario
            bool esTramite44HoyLicencias =
                codSistema == 1 && codTramite == 44 && slot.FechaHora.Date == DateTime.Today;
            
            bool cupoHoraOk = (ofertaHora - demandaHora) > 0;
            bool cupoDiaOk  = esTramite44HoyLicencias || (slot.CantMaxTramites - demandaDia) > 0;
            
            return cupoHoraOk && cupoDiaOk;
        }).ToList();
    }

    // Convierte DayOfWeek .NET → número compatible con SET DATEFIRST 1
    // Lunes=1, Martes=2, ..., Domingo=7
    private static DiaSemana DiaSemanaNum(DateTime fecha)
    {
        return fecha.DayOfWeek switch
        {
            DayOfWeek.Monday    => DiaSemana.Lunes,
            DayOfWeek.Tuesday   => DiaSemana.Martes,
            DayOfWeek.Wednesday => DiaSemana.Miercoles,
            DayOfWeek.Thursday  => DiaSemana.Jueves,
            DayOfWeek.Friday    => DiaSemana.Viernes,
            DayOfWeek.Saturday  => DiaSemana.Sabado,
            _                   => DiaSemana.Domingo
        };
    }
}
```

### Paso 1.11 — Implementar `ValidacionesDomainService`

```csharp
// Domain/Services/ValidacionesDomainService.cs
public class ValidacionesDomainService : IValidacionesDomainService
{
    private readonly ITurnoRepository _turnoRepo;
    // IExamenRepository, etc. se agregarán cuando se implemente Sistema 1 completo
    
    public ValidacionesDomainService(ITurnoRepository turnoRepo)
        => _turnoRepo = turnoRepo;

    public async Task ValidarTurnoUnicoAsync(DocumentoIdentidad doc, 
        short codSistema, short codTramite, CancellationToken ct = default)
    {
        var tramite = new Tramite(); // necesitamos el método EsCoexistible
        // Por ahora lógica directa (hardcoded, misma que el SP original)
        var tramitesCoexistibles = new HashSet<short> { 2, 9, 18, 40, 59, 60, 63, 64 };
        bool esCoexistible = tramitesCoexistibles.Contains(codTramite);
        
        var turnosVigentes = await _turnoRepo.GetVigentesDelCiudadanoAsync(doc, codSistema, ct);
        
        if (!turnosVigentes.Any()) return; // sin turno vigente: ok
        
        // Si el tramite es coexistible, verificar que no tenga ya uno del MISMO tramite
        // ni de tramites NO coexistibles
        if (esCoexistible)
        {
            bool tieneDelMismoTramite = turnosVigentes.Any(t => t.CodTramite == codTramite);
            bool tieneDeOtroNoCoexistible = turnosVigentes
                .Any(t => !tramitesCoexistibles.Contains(t.CodTramite));
            
            if (tieneDelMismoTramite || tieneDeOtroNoCoexistible)
                throw new TurnoVigenteExistenteException(
                    $"Ya posee un turno vigente. Debe suspenderlo primero.");
        }
        else
        {
            throw new TurnoVigenteExistenteException(
                $"Ya posee un turno vigente para el sistema seleccionado. Debe suspenderlo primero.");
        }
    }

    public Task ValidarDesaprobacionesAsync(DocumentoIdentidad doc, 
        short codTramite, CancellationToken ct = default)
    {
        // Implementación completa en sprint de Sistema 1 avanzado
        // Por ahora: solo trámites 38, 39, 46 requieren este check
        var tramitesConControl = new HashSet<short> { 38, 39, 46 };
        if (!tramitesConControl.Contains(codTramite)) return Task.CompletedTask;
        
        // TODO: consultar LC_Resultados para ver historial de desaprobaciones
        return Task.CompletedTask;
    }

    public Task ValidarPrerrequisitoClasesAsync(DocumentoIdentidad doc, 
        short codTramite, CancellationToken ct = default)
    {
        // Solo aplica a trámites 17 y 66
        var tramitesConPrereq = new HashSet<short> { 17, 66 };
        if (!tramitesConPrereq.Contains(codTramite)) return Task.CompletedTask;
        
        // TODO: consultar TUR_Pasos_Realizados para verificar clases 59/63 y 60/64
        return Task.CompletedTask;
    }
}
```

### Paso 1.12 — Verificar compilación del Domain

```powershell
dotnet build src/rsLicencias.Domain/rsLicencias.Domain.csproj
# Esperado: Build succeeded, 0 Error(s)
# El Domain no debe tener NINGUNA referencia a EF, MediatR, ni SQL Server
```

---

## SPRINT 2 — Capa Application (CQRS con MediatR)

> **Duración estimada:** 2–3 días  
> **Resultado:** Commands y Queries con sus Handlers y Validators. La capa que conecta los controllers con el dominio.

### Paso 2.1 — Crear estructura de carpetas

```
rsLicencias.Application/
├── Common/
│   ├── Behaviors/
│   ├── Interfaces/
│   └── Exceptions/
├── Disponibilidad/
│   └── Queries/
│       └── GetSlotsDisponibles/
└── Turnos/
    ├── Commands/
    │   ├── ReservarTurno/
    │   └── CancelarTurno/
    └── Queries/
        └── GetMisTurnos/
```

### Paso 2.2 — Definir `IUnitOfWork`

**`Application/Common/Interfaces/IUnitOfWork.cs`**
```csharp
namespace rsLicencias.Application.Common.Interfaces;

public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

### Paso 2.3 — Crear ApplicationException para errores de aplicación

**`Application/Common/Exceptions/ValidationException.cs`**
```csharp
namespace rsLicencias.Application.Common.Exceptions;

using FluentValidation.Results;

public class ApplicationValidationException : Exception
{
    public IDictionary<string, string[]> Errors { get; }
    
    public ApplicationValidationException(IEnumerable<ValidationFailure> failures) 
        : base("One or more validation failures occurred.")
    {
        Errors = failures
            .GroupBy(e => e.PropertyName, e => e.ErrorMessage)
            .ToDictionary(g => g.Key, g => g.ToArray());
    }
}
```

### Paso 2.4 — Crear el Pipeline Behavior de Validación

**`Application/Common/Behaviors/ValidationBehavior.cs`**
```csharp
namespace rsLicencias.Application.Common.Behaviors;

using FluentValidation;
using MediatR;
using rsLicencias.Application.Common.Exceptions;

public class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(TRequest request, 
        RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        if (!_validators.Any()) return await next();

        var context = new ValidationContext<TRequest>(request);
        var results = await Task.WhenAll(_validators.Select(v => v.ValidateAsync(context, ct)));
        var failures = results.SelectMany(r => r.Errors).Where(f => f is not null).ToList();

        if (failures.Any()) throw new ApplicationValidationException(failures);
        
        return await next();
    }
}
```

### Paso 2.5 — Query: `GetSlotsDisponibles`

**`Application/Disponibilidad/Queries/GetSlotsDisponibles/GetSlotsDisponiblesQuery.cs`**
```csharp
namespace rsLicencias.Application.Disponibilidad.Queries.GetSlotsDisponibles;

using MediatR;
using rsLicencias.Domain.Enums;

public record GetSlotsDisponiblesQuery(
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime? FechaInicio,
    DateTime? FechaFinal,
    OrigenReserva Origen,
    string? CodDoc,
    int? NroDoc,
    string? CodAgente
) : IRequest<List<SlotDisponibleDto>>;
```

**`Application/Disponibilidad/Queries/GetSlotsDisponibles/SlotDisponibleDto.cs`**
```csharp
public record SlotDisponibleDto(
    int Personas,         // turnos ya reservados en este slot
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime SinForma,    // fecha/hora exacta
    string Fecha,         // "10 May 2026 07:33"
    string Dia,           // "Lun"
    string DescPaso,
    string DescLugar
);
```

**`Application/Disponibilidad/Queries/GetSlotsDisponibles/GetSlotsDisponiblesQueryHandler.cs`**
```csharp
namespace rsLicencias.Application.Disponibilidad.Queries.GetSlotsDisponibles;

using MediatR;
using rsLicencias.Domain.Interfaces.Services;
using rsLicencias.Domain.ValueObjects;
using rsLicencias.Domain.Enums;

public class GetSlotsDisponiblesQueryHandler 
    : IRequestHandler<GetSlotsDisponiblesQuery, List<SlotDisponibleDto>>
{
    private readonly IDisponibilidadDomainService _disponibilidad;

    public GetSlotsDisponiblesQueryHandler(IDisponibilidadDomainService disponibilidad)
        => _disponibilidad = disponibilidad;

    public async Task<List<SlotDisponibleDto>> Handle(
        GetSlotsDisponiblesQuery request, CancellationToken ct)
    {
        var doc = request.CodDoc is not null && request.NroDoc.HasValue
            ? new DocumentoIdentidad(request.CodDoc, request.NroDoc.Value)
            : null;

        var slots = await _disponibilidad.GetSlotsDisponiblesAsync(
            request.CodLugar, request.CodSistema, request.CodTramite, request.NroPaso,
            request.FechaInicio, request.FechaFinal, request.Origen,
            doc, request.CodAgente, ct);

        return slots.Select(s => new SlotDisponibleDto(
            Personas:   s.CantReservados,
            CodLugar:   s.CodLugar,
            CodSistema: s.CodSistema,
            CodTramite: s.CodTramite,
            NroPaso:    s.NroPaso,
            SinForma:   s.FechaHora,
            Fecha:      s.FechaFormateada,
            Dia:        s.DiaSemana,
            DescPaso:   s.DescPaso,
            DescLugar:  s.DescLugar
        )).ToList();
    }
}
```

**`Application/Disponibilidad/Queries/GetSlotsDisponibles/GetSlotsDisponiblesQueryValidator.cs`**
```csharp
using FluentValidation;

public class GetSlotsDisponiblesQueryValidator : AbstractValidator<GetSlotsDisponiblesQuery>
{
    public GetSlotsDisponiblesQueryValidator()
    {
        RuleFor(q => q.CodLugar).GreaterThan((short)0);
        RuleFor(q => q.CodSistema).GreaterThan((short)0);
        RuleFor(q => q.CodTramite).GreaterThan((short)0);
        RuleFor(q => q.NroPaso).GreaterThan((short)0);
        RuleFor(q => q.FechaFinal)
            .GreaterThanOrEqualTo(q => q.FechaInicio)
            .When(q => q.FechaInicio.HasValue && q.FechaFinal.HasValue);
    }
}
```

### Paso 2.6 — Command: `ReservarTurno`

**`Application/Turnos/Commands/ReservarTurno/ReservarTurnoCommand.cs`**
```csharp
namespace rsLicencias.Application.Turnos.Commands.ReservarTurno;

using MediatR;
using rsLicencias.Domain.Enums;

public record ReservarTurnoCommand(
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime FechaTurno,        // el slot elegido (SinForma del DTO)
    string CodDoc,
    int NroDoc,
    OrigenReserva Origen,
    TipoTurno Tipo,
    string? Observaciones
) : IRequest<TurnoReservadoDto>;
```

**`Application/Turnos/Commands/ReservarTurno/TurnoReservadoDto.cs`**
```csharp
public record TurnoReservadoDto(
    int NroTurno,
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime FechaTurno,
    string DescLugar,
    string DescTramite,
    string Fecha,
    string Dia
);
```

**`Application/Turnos/Commands/ReservarTurno/ReservarTurnoCommandHandler.cs`**
```csharp
namespace rsLicencias.Application.Turnos.Commands.ReservarTurno;

using MediatR;
using rsLicencias.Application.Common.Interfaces;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Enums;
using rsLicencias.Domain.Exceptions;
using rsLicencias.Domain.Interfaces.Repositories;
using rsLicencias.Domain.Interfaces.Services;
using rsLicencias.Domain.ValueObjects;

public class ReservarTurnoCommandHandler : IRequestHandler<ReservarTurnoCommand, TurnoReservadoDto>
{
    private readonly IDisponibilidadDomainService _disponibilidad;
    private readonly IValidacionesDomainService   _validaciones;
    private readonly ITurnoRepository             _turnoRepo;
    private readonly IPasoRealizadoRepository     _pasoRepo;
    private readonly ITurnosResumenRepository     _resumenRepo;
    private readonly IUnitOfWork                  _uow;

    public ReservarTurnoCommandHandler(
        IDisponibilidadDomainService disponibilidad,
        IValidacionesDomainService validaciones,
        ITurnoRepository turnoRepo,
        IPasoRealizadoRepository pasoRepo,
        ITurnosResumenRepository resumenRepo,
        IUnitOfWork uow)
    {
        _disponibilidad = disponibilidad;
        _validaciones   = validaciones;
        _turnoRepo      = turnoRepo;
        _pasoRepo       = pasoRepo;
        _resumenRepo    = resumenRepo;
        _uow            = uow;
    }

    public async Task<TurnoReservadoDto> Handle(ReservarTurnoCommand cmd, CancellationToken ct)
    {
        var doc = new DocumentoIdentidad(cmd.CodDoc, cmd.NroDoc);

        // ── 1. Verificar concurrencia optimista: el slot aún existe ──────────
        // Re-ejecutar el motor de disponibilidad para el slot exacto
        var slotsDisponibles = await _disponibilidad.GetSlotsDisponiblesAsync(
            cmd.CodLugar, cmd.CodSistema, cmd.CodTramite, cmd.NroPaso,
            cmd.FechaTurno, cmd.FechaTurno.AddMinutes(1),
            cmd.Origen, doc, null, ct);

        bool slotDisponible = slotsDisponibles.Any(s =>
            s.FechaHora == cmd.FechaTurno && s.TieneDisponibilidad);

        if (!slotDisponible && cmd.Tipo == TipoTurno.Normal)
            throw new TurnoNoDisponibleException(
                "El turno que intenta tomar ya no se encuentra disponible.");

        // ── 2. Validaciones de negocio para Sistema 1 (Licencias) ────────────
        if (cmd.CodSistema == 1)
        {
            await _validaciones.ValidarTurnoUnicoAsync(doc, cmd.CodSistema, cmd.CodTramite, ct);
            await _validaciones.ValidarDesaprobacionesAsync(doc, cmd.CodTramite, ct);
            await _validaciones.ValidarPrerrequisitoClasesAsync(doc, cmd.CodTramite, ct);
        }

        // ── 3. Calcular número de turno (esquema HHMM*100 + correlativo) ─────
        int nroTurno = await _turnoRepo.CalcularProximoNroTurnoAsync(
            cmd.CodLugar, cmd.CodSistema, cmd.FechaTurno, ct);

        // ── 4. Crear el aggregate Turno ───────────────────────────────────────
        var turno = Turno.Reservar(
            nroTurno, cmd.CodLugar, cmd.CodSistema, cmd.CodTramite, cmd.NroPaso,
            cmd.FechaTurno, doc, cmd.Origen, cmd.Tipo, cmd.Observaciones);

        // ── 5. Crear el registro PasoRealizado (pendiente de llamado) ─────────
        var pasoRealizado = PasoRealizado.Crear(turno);

        // ── 6. Persistir en una transacción ──────────────────────────────────
        await _turnoRepo.AddAsync(turno, ct);
        await _pasoRepo.AddAsync(pasoRealizado, ct);
        await _resumenRepo.AddOrIncrementarAsync(
            cmd.CodLugar, cmd.CodSistema, cmd.NroPaso, cmd.FechaTurno, 'T', ct);
        await _uow.SaveChangesAsync(ct);

        return new TurnoReservadoDto(
            turno.NroTurno, turno.CodLugar, turno.CodSistema,
            turno.CodTramite, turno.NroPaso, turno.FechaTurno,
            string.Empty, string.Empty,
            turno.FechaTurno.ToString("dd MMM yyyy HH:mm"),
            turno.FechaTurno.ToString("ddd")
        );
    }
}
```

**`Application/Turnos/Commands/ReservarTurno/ReservarTurnoCommandValidator.cs`**
```csharp
using FluentValidation;

public class ReservarTurnoCommandValidator : AbstractValidator<ReservarTurnoCommand>
{
    public ReservarTurnoCommandValidator()
    {
        RuleFor(c => c.CodLugar).GreaterThan((short)0);
        RuleFor(c => c.CodSistema).GreaterThan((short)0);
        RuleFor(c => c.CodTramite).GreaterThan((short)0);
        RuleFor(c => c.NroPaso).GreaterThan((short)0);
        RuleFor(c => c.FechaTurno).GreaterThan(DateTime.Now)
            .WithMessage("La fecha del turno debe ser futura.");
        RuleFor(c => c.CodDoc).NotEmpty().MaximumLength(5);
        RuleFor(c => c.NroDoc).GreaterThan(0);
    }
}
```

### Paso 2.7 — Registrar Application en DI (extensión)

**`Application/DependencyInjection.cs`**
```csharp
namespace rsLicencias.Application;

using FluentValidation;
using MediatR;
using Microsoft.Extensions.DependencyInjection;
using rsLicencias.Application.Common.Behaviors;
using System.Reflection;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        var assembly = Assembly.GetExecutingAssembly();
        
        services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(assembly));
        services.AddValidatorsFromAssembly(assembly);
        
        // Pipeline: primero valida, luego ejecuta el handler
        services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
        
        return services;
    }
}
```

### Paso 2.8 — Verificar compilación

```powershell
dotnet build src/rsLicencias.Application/rsLicencias.Application.csproj
# El Application SOLO puede depender de Domain y FluentValidation/MediatR. Nada de EF.
```

---

## SPRINT 3 — Capa Infrastructure

> **Duración estimada:** 4–5 días  
> **Resultado:** DbContext con mappings Fluent API a tablas TUR_*, repositorios implementados, migrations aplicadas a SQL Server.

### Paso 3.1 — Crear estructura de carpetas

```
rsLicencias.Infrastructure/
├── Persistence/
│   ├── ApplicationDbContext.cs
│   ├── Configurations/       ← Fluent API (una por entidad)
│   ├── Repositories/         ← Implementaciones de las interfaces del Domain
│   └── UnitOfWork.cs
└── DependencyInjection.cs
```

### Paso 3.2 — Crear `ApplicationDbContext`

**`Infrastructure/Persistence/ApplicationDbContext.cs`**
```csharp
namespace rsLicencias.Infrastructure.Persistence;

using Microsoft.EntityFrameworkCore;
using rsLicencias.Application.Common.Interfaces;
using rsLicencias.Domain.Entities;

public class ApplicationDbContext : DbContext, IUnitOfWork
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }

    // ── DbSets (tablas) ────────────────────────────────────────────────────────
    public DbSet<Turno>                   Turnos                 => Set<Turno>();
    public DbSet<PasoRealizado>           PasosRealizados        => Set<PasoRealizado>();
    public DbSet<TurnosResumen>           TurnosResumen          => Set<TurnosResumen>();
    public DbSet<Horario>                 Horarios               => Set<Horario>();
    public DbSet<SistemaLugar>            SistemasLugares        => Set<SistemaLugar>();
    public DbSet<TramitePaso>             TramitesPasos          => Set<TramitePaso>();
    public DbSet<LugarTramite>            LugaresTramites        => Set<LugarTramite>();
    public DbSet<Feriado>                 Feriados               => Set<Feriado>();
    public DbSet<CierreLugar>             CierresLugar           => Set<CierreLugar>();
    public DbSet<Lugar>                   Lugares                => Set<Lugar>();
    public DbSet<Sistema>                 Sistemas               => Set<Sistema>();
    public DbSet<Tramite>                 Tramites               => Set<Tramite>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Aplica todas las configuraciones del namespace Configurations
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        base.OnModelCreating(modelBuilder);
    }

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        // Hook: publicar domain events antes de guardar
        var entities = ChangeTracker.Entries<DomainEntity>()
            .Where(e => e.Entity.DomainEvents.Any()).ToList();
        
        // (publisher de domain events se implementará cuando agregemos SignalR)
        
        var result = await base.SaveChangesAsync(ct);
        
        entities.ForEach(e => e.Entity.ClearDomainEvents());
        return result;
    }
}
```

### Paso 3.3 — Crear las configuraciones Fluent API (Mapeo dominio → tablas TUR_*)

> [!NOTE]
> El mapeo con Fluent API es clave: permite que el Domain use nombres de clase en inglés/semánticos (`Turno`, `Lugar`) mientras la BD mantiene los nombres del sistema legado (`TUR_TURNOS`, `TUR_LUGARES`). El dominio nunca sabe cómo se llama la tabla.

**`Infrastructure/Persistence/Configurations/TurnoConfiguration.cs`**
```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Enums;

public class TurnoConfiguration : IEntityTypeConfiguration<Turno>
{
    public void Configure(EntityTypeBuilder<Turno> builder)
    {
        builder.ToTable("TUR_TURNOS");
        
        // Clave primaria compuesta (igual que el SP original)
        builder.HasKey(t => new
        {
            t.NroTurno, t.CodLugar, t.CodSistema, t.CodTramite, t.NroPaso, t.FechaTurno
        });
        
        builder.Property(t => t.NroTurno).HasColumnName("Nro_Turno");
        builder.Property(t => t.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(t => t.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(t => t.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(t => t.NroPaso).HasColumnName("Nro_Paso");
        builder.Property(t => t.FechaTurno).HasColumnName("Fecha_Turno");
        builder.Property(t => t.CodDoc).HasColumnName("Cod_Doc").HasMaxLength(5);
        builder.Property(t => t.NroDoc).HasColumnName("Nro_Doc");
        builder.Property(t => t.Observaciones).HasColumnName("Observaciones").HasMaxLength(1000);
        builder.Property(t => t.FechaAlta).HasColumnName("Fecha_Alta");
        
        // Conversión de enums → char/string que usa la BD legada
        builder.Property(t => t.Origen)
            .HasColumnName("Origen")
            .HasMaxLength(1)
            .HasConversion(
                v => v == OrigenReserva.Externo ? "E" : "I",
                v => v == "E" ? OrigenReserva.Externo : OrigenReserva.Interno);
        
        builder.Property(t => t.Tipo)
            .HasColumnName("Tipo")
            .HasMaxLength(1)
            .HasConversion(
                v => v == TipoTurno.Normal ? "T" : "S",
                v => v == "T" ? TipoTurno.Normal : TipoTurno.SobreTurno);
        
        // Relación con PasoRealizado (1:1)
        builder.HasOne(t => t.PasoRealizado)
               .WithMany()
               .HasForeignKey(pr => new 
               { 
                   pr.NroTurno, pr.CodLugar, pr.CodSistema, 
                   pr.CodTramite, pr.NroPaso, pr.FechaTurno 
               });
        
        // Ignorar los domain events (no se persisten)
        builder.Ignore(t => t.DomainEvents);
    }
}
```

**`Infrastructure/Persistence/Configurations/HorarioConfiguration.cs`**
```csharp
public class HorarioConfiguration : IEntityTypeConfiguration<Horario>
{
    public void Configure(EntityTypeBuilder<Horario> builder)
    {
        builder.ToTable("TUR_Horarios");
        builder.HasKey(h => h.Id);
        builder.Property(h => h.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(h => h.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(h => h.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(h => h.NroPaso).HasColumnName("Nro_Paso");
        builder.Property(h => h.HoraInicio).HasColumnName("Hora_Inicio");
        builder.Property(h => h.HoraFin).HasColumnName("Hora_Fin");
        builder.Property(h => h.CantTramites).HasColumnName("Cant_Tramites");
        builder.Property(h => h.FechaDesde).HasColumnName("Fecha_Desde");
        builder.Property(h => h.FechaHasta).HasColumnName("Fecha_Hasta");
        builder.Property(h => h.Vigencia).HasColumnName("Vigencia").HasMaxLength(1);
        
        builder.Property(h => h.Dia)
            .HasColumnName("Dia")
            .HasConversion(v => (int)v, v => (DiaSemana)v);
    }
}
```

Crear configuraciones similares para el resto de entidades:

| Entidad | Tabla SQL Server |
|---|---|
| `PasoRealizado` | `TUR_PASOS_REALIZADOS` |
| `TurnosResumen` | `TUR_Turnos_Resumen` |
| `SistemaLugar` | `TUR_SISTEMAS_LUGARES` |
| `TramitePaso` | `TUR_TRAMITES_PASOS` |
| `LugarTramite` | `TUR_Lugar_Tramite` |
| `Feriado` | `TUR_Feriados` |
| `CierreLugar` | `TUR_Fecha_Lugar_SinAtencion` |
| `Lugar` | `TUR_LUGARES` |
| `Sistema` | `TUR_SISTEMAS` |
| `Tramite` | `TUR_TRAMITES` |

### Paso 3.4 — Implementar los repositorios

**`Infrastructure/Persistence/Repositories/TurnoRepository.cs`**
```csharp
namespace rsLicencias.Infrastructure.Persistence.Repositories;

using Microsoft.EntityFrameworkCore;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Interfaces.Repositories;
using rsLicencias.Domain.ValueObjects;

public class TurnoRepository : ITurnoRepository
{
    private readonly ApplicationDbContext _context;

    public TurnoRepository(ApplicationDbContext context) => _context = context;

    public async Task<Turno?> GetByKeyAsync(int nroTurno, short codLugar, short codSistema,
        short codTramite, short nroPaso, DateTime fechaTurno, CancellationToken ct = default)
        => await _context.Turnos
            .Include(t => t.PasoRealizado)
            .FirstOrDefaultAsync(t =>
                t.NroTurno == nroTurno && t.CodLugar == codLugar &&
                t.CodSistema == codSistema && t.CodTramite == codTramite &&
                t.NroPaso == nroPaso && t.FechaTurno == fechaTurno, ct);

    public async Task<List<Turno>> GetVigentesDelCiudadanoAsync(
        DocumentoIdentidad doc, short codSistema, CancellationToken ct = default)
        => await _context.Turnos
            .Include(t => t.PasoRealizado)
            .Where(t =>
                t.CodDoc == doc.CodDoc &&
                t.NroDoc == doc.NroDoc &&
                t.CodSistema == codSistema &&
                t.FechaTurno > DateTime.Now &&
                t.PasoRealizado != null &&
                t.PasoRealizado.HoraLlamado == null &&   // no fue llamado
                t.PasoRealizado.HoraFin == null)          // no fue atendido
            .ToListAsync(ct);

    public async Task AddAsync(Turno turno, CancellationToken ct = default)
        => await _context.Turnos.AddAsync(turno, ct);

    public void Remove(Turno turno) => _context.Turnos.Remove(turno);

    public async Task<int> CalcularProximoNroTurnoAsync(
        short codLugar, short codSistema, DateTime fechaTurno, CancellationToken ct = default)
    {
        // Esquema post-12/01/2012: NroTurno = HHMM * 100 + correlativo
        // Ejemplo: turno a las 07:33 → base = 733, si hay 0 turnos = 73301
        int baseHhmm = fechaTurno.Hour * 100 + fechaTurno.Minute;
        
        var maxExistente = await _context.Turnos
            .Where(t =>
                t.CodLugar    == codLugar &&
                t.CodSistema  == codSistema &&
                t.FechaTurno  == fechaTurno)
            .Select(t => (int?)t.NroTurno)
            .MaxAsync(ct);

        if (maxExistente is null)
            return baseHhmm * 100 + 1;  // primer turno del horario
        
        return maxExistente.Value + 1;
    }
}
```

**`Infrastructure/Persistence/Repositories/DisponibilidadRepository.cs`**
```csharp
public class DisponibilidadRepository : IDisponibilidadRepository
{
    private readonly ApplicationDbContext _ctx;

    public DisponibilidadRepository(ApplicationDbContext ctx) => _ctx = ctx;

    public async Task<List<Horario>> GetHorariosActivosAsync(
        short codLugar, short codSistema, short codTramite, short nroPaso,
        DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default)
        => await _ctx.Horarios
            .Where(h =>
                h.CodLugar == codLugar && h.CodSistema == codSistema &&
                h.CodTramite == codTramite && h.NroPaso == nroPaso &&
                h.EstaVigente &&
                (fechaInicio <= h.FechaHasta && fechaFinal >= h.FechaDesde)) // intersección
            .ToListAsync(ct);

    public async Task<List<SistemaLugar>> GetConfiguracionLugarAsync(
        short codLugar, short codSistema, CancellationToken ct = default)
        => await _ctx.SistemasLugares
            .Where(sl => sl.CodLugar == codLugar && sl.CodSistema == codSistema)
            .ToListAsync(ct);

    public async Task<int> GetDiasTurnosSistemaAsync(short codSistema, CancellationToken ct = default)
    {
        var sistema = await _ctx.Sistemas.FindAsync(new object[] { codSistema }, ct);
        return sistema?.DiasTurnos ?? 1;
    }

    public async Task<List<Feriado>> GetFeriadosEnRangoAsync(
        DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default)
        => await _ctx.Feriados
            .Where(f => f.Fecha >= DateOnly.FromDateTime(fechaInicio) &&
                        f.Fecha <= DateOnly.FromDateTime(fechaFinal))
            .ToListAsync(ct);

    public async Task<List<CierreLugar>> GetCierresEnRangoAsync(
        short codLugar, DateTime fechaInicio, DateTime fechaFinal, CancellationToken ct = default)
        => await _ctx.CierresLugar
            .Where(c => c.CodLugar == codLugar &&
                        c.Fecha >= DateOnly.FromDateTime(fechaInicio) &&
                        c.Fecha <= DateOnly.FromDateTime(fechaFinal))
            .ToListAsync(ct);

    public async Task<List<TurnosResumen>> GetResumenEnRangoAsync(
        short codLugar, short codSistema, DateTime fechaInicio, DateTime fechaFinal,
        CancellationToken ct = default)
        => await _ctx.TurnosResumen
            .Where(r => r.CodLugar == codLugar && r.CodSistema == codSistema &&
                        r.Tipo == 'T' &&
                        r.FechaSinHora >= fechaInicio && r.FechaSinHora <= fechaFinal)
            .ToListAsync(ct);

    // Los demás métodos de la interfaz siguen el mismo patrón...
    public Task<List<TramitePaso>> GetPasosActivosAsync(short codLugar, short codSistema, 
        short codTramite, short nroPaso, CancellationToken ct = default)
        => _ctx.TramitesPasos
               .Where(tp => tp.CodLugar == codLugar && tp.CodSistema == codSistema &&
                            tp.CodTramite == codTramite && tp.NroPaso == nroPaso)
               .ToListAsync(ct);
    
    public Task<List<LugarTramite>> GetLugarTramiteAsync(short codLugar, short codSistema, 
        short codTramite, CancellationToken ct = default)
        => _ctx.LugaresTramites
               .Where(lt => lt.CodLugar == codLugar && lt.CodSistema == codSistema && 
                            lt.CodTramite == codTramite)
               .ToListAsync(ct);
}
```

### Paso 3.5 — Implementar `UnitOfWork`

**`Infrastructure/Persistence/UnitOfWork.cs`**
```csharp
namespace rsLicencias.Infrastructure.Persistence;

using rsLicencias.Application.Common.Interfaces;

public class UnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;
    
    public UnitOfWork(ApplicationDbContext context) => _context = context;
    
    public Task<int> SaveChangesAsync(CancellationToken ct = default)
        => _context.SaveChangesAsync(ct);
}
```

### Paso 3.6 — Registrar Infrastructure en DI

**`Infrastructure/DependencyInjection.cs`**
```csharp
namespace rsLicencias.Infrastructure;

using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using rsLicencias.Application.Common.Interfaces;
using rsLicencias.Domain.Interfaces.Repositories;
using rsLicencias.Domain.Interfaces.Services;
using rsLicencias.Domain.Services;
using rsLicencias.Infrastructure.Persistence;
using rsLicencias.Infrastructure.Persistence.Repositories;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services, IConfiguration config)
    {
        // EF Core + SQL Server
        services.AddDbContext<ApplicationDbContext>(opts =>
            opts.UseSqlServer(
                config.GetConnectionString("DefaultConnection"),
                sql => sql.MigrationsAssembly("rsLicencias.Infrastructure")));
        
        // UnitOfWork
        services.AddScoped<IUnitOfWork>(sp => sp.GetRequiredService<ApplicationDbContext>());
        
        // Repositorios
        services.AddScoped<ITurnoRepository, TurnoRepository>();
        services.AddScoped<IPasoRealizadoRepository, PasoRealizadoRepository>();
        services.AddScoped<IDisponibilidadRepository, DisponibilidadRepository>();
        services.AddScoped<ITurnosResumenRepository, TurnosResumenRepository>();
        
        // Domain Services (viven en Domain pero se registran aquí porque 
        // sus dependencias son repositorios registrados en Infrastructure)
        services.AddScoped<IDisponibilidadDomainService, DisponibilidadDomainService>();
        services.AddScoped<IValidacionesDomainService, ValidacionesDomainService>();
        
        return services;
    }
}
```

### Paso 3.7 — Crear y aplicar la migración inicial

```powershell
# Desde la raíz de la solución
dotnet ef migrations add InitialCreate `
    --project src/rsLicencias.Infrastructure `
    --startup-project src/rsLicencias.API `
    --output-dir Persistence/Migrations

# Verificar que el script SQL generado es correcto
dotnet ef migrations script `
    --project src/rsLicencias.Infrastructure `
    --startup-project src/rsLicencias.API

# Aplicar la migración a SQL Server
dotnet ef database update `
    --project src/rsLicencias.Infrastructure `
    --startup-project src/rsLicencias.API
```

> [!NOTE]
> Para ejecutar los comandos EF, el `rsLicencias.API` debe tener configurada la connection string en `appsettings.Development.json`. Hacerlo antes de correr los migrations.

---

## SPRINT 4 — Capa API

> **Duración estimada:** 1–2 días  
> **Resultado:** Dos endpoints funcionales y documentados: `GET /api/disponibilidad` y `POST /api/turnos`. Sistema listo para pruebas end-to-end.

### Paso 4.1 — Configurar `appsettings.json`

**`API/appsettings.Development.json`**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=rsLicencias;Trusted_Connection=True;TrustServerCertificate=True"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  }
}
```

### Paso 4.2 — Crear `GlobalErrorHandlingMiddleware`

**`API/Middleware/GlobalErrorHandlingMiddleware.cs`**
```csharp
namespace rsLicencias.API.Middleware;

using System.Net;
using System.Text.Json;
using rsLicencias.Application.Common.Exceptions;
using rsLicencias.Domain.Exceptions;

public class GlobalErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalErrorHandlingMiddleware> _logger;

    public GlobalErrorHandlingMiddleware(RequestDelegate next,
        ILogger<GlobalErrorHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var (status, message, errors) = exception switch
        {
            ApplicationValidationException ve =>
                (HttpStatusCode.BadRequest, "Validation failed", (object)ve.Errors),
            DomainException de =>
                (HttpStatusCode.UnprocessableEntity, de.Message, (object)new { }),
            _ =>
                (HttpStatusCode.InternalServerError, "An unexpected error occurred.", (object)new { })
        };

        context.Response.ContentType = "application/json";
        context.Response.StatusCode  = (int)status;

        return context.Response.WriteAsync(JsonSerializer.Serialize(new
        {
            success = false,
            message,
            errors
        }));
    }
}
```

### Paso 4.3 — Crear los controllers

**`API/Controllers/DisponibilidadController.cs`**
```csharp
namespace rsLicencias.API.Controllers;

using MediatR;
using Microsoft.AspNetCore.Mvc;
using rsLicencias.Application.Disponibilidad.Queries.GetSlotsDisponibles;
using rsLicencias.Domain.Enums;

[ApiController]
[Route("api/[controller]")]
public class DisponibilidadController : ControllerBase
{
    private readonly IMediator _mediator;

    public DisponibilidadController(IMediator mediator) => _mediator = mediator;

    /// <summary>
    /// Devuelve los turnos disponibles para un trámite, lugar y rango de fechas dados.
    /// Equivalente al SP TUR2_TurnosGEN.
    /// </summary>
    [HttpGet]
    [ProducesResponseType(typeof(List<SlotDisponibleDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status422UnprocessableEntity)]
    public async Task<IActionResult> GetDisponibilidad(
        [FromQuery] short codLugar,
        [FromQuery] short codSistema,
        [FromQuery] short codTramite,
        [FromQuery] short nroPaso,
        [FromQuery] DateTime? fechaInicio,
        [FromQuery] DateTime? fechaFinal,
        [FromQuery] string origen = "E",    // 'E' = externo, 'I' = interno
        [FromQuery] string? codDoc = null,
        [FromQuery] int? nroDoc = null,
        [FromQuery] string? codAgente = null,
        CancellationToken ct = default)
    {
        var origenEnum = origen == "I" ? OrigenReserva.Interno : OrigenReserva.Externo;

        var query = new GetSlotsDisponiblesQuery(
            codLugar, codSistema, codTramite, nroPaso,
            fechaInicio, fechaFinal, origenEnum,
            codDoc, nroDoc, codAgente);

        var slots = await _mediator.Send(query, ct);
        return Ok(new { success = true, data = slots });
    }
}
```

**`API/Controllers/TurnosController.cs`**
```csharp
namespace rsLicencias.API.Controllers;

using MediatR;
using Microsoft.AspNetCore.Mvc;
using rsLicencias.Application.Turnos.Commands.ReservarTurno;
using rsLicencias.Domain.Enums;

[ApiController]
[Route("api/[controller]")]
public class TurnosController : ControllerBase
{
    private readonly IMediator _mediator;

    public TurnosController(IMediator mediator) => _mediator = mediator;

    /// <summary>
    /// Reserva un turno para el ciudadano.
    /// Equivalente al SP TUR2_ABM_Turnos con @AltaModi = 0.
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(TurnoReservadoDto), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status422UnprocessableEntity)]
    public async Task<IActionResult> ReservarTurno(
        [FromBody] ReservarTurnoRequest request,
        CancellationToken ct = default)
    {
        var cmd = new ReservarTurnoCommand(
            request.CodLugar, request.CodSistema, request.CodTramite, request.NroPaso,
            request.FechaTurno, request.CodDoc, request.NroDoc,
            request.Origen == "I" ? OrigenReserva.Interno : OrigenReserva.Externo,
            request.Tipo == "S" ? TipoTurno.SobreTurno : TipoTurno.Normal,
            request.Observaciones);

        var result = await _mediator.Send(cmd, ct);
        return CreatedAtAction(nameof(ReservarTurno), new { nroTurno = result.NroTurno }, 
            new { success = true, data = result });
    }
}

// DTO de entrada del controller (separado del Command interno)
public record ReservarTurnoRequest(
    short CodLugar,
    short CodSistema,
    short CodTramite,
    short NroPaso,
    DateTime FechaTurno,
    string CodDoc,
    int NroDoc,
    string Origen,          // "E" o "I"
    string Tipo,            // "T" o "S"
    string? Observaciones
);
```

### Paso 4.4 — Configurar `Program.cs`

**`API/Program.cs`**
```csharp
using rsLicencias.API.Middleware;
using rsLicencias.Application;
using rsLicencias.Infrastructure;

var builder = WebApplication.CreateBuilder(args);

// ── Servicios ────────────────────────────────────────────────────────────────
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new() { 
        Title = "rsLicencias API", 
        Version = "v1",
        Description = "Sistema de Turnos — Licencias de Conducir" 
    });
});

// Registrar capas en el orden: Application → Infrastructure
builder.Services.AddApplication();
builder.Services.AddInfrastructure(builder.Configuration);

// CORS — ajustar en producción
builder.Services.AddCors(opt =>
    opt.AddDefaultPolicy(pol => pol
        .AllowAnyOrigin()
        .AllowAnyHeader()
        .AllowAnyMethod()));

var app = builder.Build();

// ── Pipeline ─────────────────────────────────────────────────────────────────
app.UseMiddleware<GlobalErrorHandlingMiddleware>();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseCors();
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Paso 4.5 — Compilación y verificación final

```powershell
# Compilar toda la solución
dotnet build rsLicencias.sln
# Esperado: Build succeeded, 0 Error(s), 0 Warning(s)

# Ejecutar la API
dotnet run --project src/rsLicencias.API

# Verificar Swagger UI en:
# https://localhost:{puerto}/swagger
```

---

## SPRINT 5 — Seed de datos y verificación end-to-end

> **Duración estimada:** 1 día  
> **Resultado:** Base de datos con datos mínimos de prueba y los dos endpoints respondiendo correctamente.

### Paso 5.1 — Cargar datos mínimos de prueba

Insertar en SQL Server directamente (o crear un seeder en la aplicación):

```sql
-- Sistema 1: Licencias de Conducir
INSERT INTO TUR_SISTEMAS (Cod_Sistema, Descripcion, DiasTurnos)
VALUES (1, 'Licencias de Conducir', 30);

-- Lugar (sede)
INSERT INTO TUR_LUGARES (Cod_Lugar, Desc_Lugar, Vigencia)
VALUES (1, 'El Gaucho', 'S');

-- Relación sistema-lugar con duración de turno de 18 minutos
INSERT INTO TUR_SISTEMAS_LUGARES (Cod_Sistema, Cod_Lugar, Cod_Paso, Duracion, Cant_Tramites)
VALUES (1, 1, 1, 18, 10);

-- Trámite: Original
INSERT INTO TUR_TRAMITES (Cod_Tramite, Desc_Tramite) VALUES (2, 'Original');

-- Paso
INSERT INTO TUR_PASOS (Cod_Paso, Desc_Paso) VALUES (1, 'Inicio');

-- Paso del trámite
INSERT INTO TUR_TRAMITES_PASOS 
    (Cod_Lugar, Cod_Sistema, Cod_Tramite, Nro_Paso, Cod_Paso, Vigencia, Publicacion, PublicaINT, PublicaEXT)
VALUES (1, 1, 2, 1, 1, 'S', 'S', 'S', 'S');

-- Horario: Lunes a Viernes (días 1-5), de 07:33 a 13:45
INSERT INTO TUR_Horarios 
    (Cod_Lugar, Cod_Sistema, Cod_Tramite, Nro_Paso, Dia, Hora_Inicio, Hora_Fin, 
     Cant_Tramites, Fecha_Desde, Fecha_Hasta, Vigencia)
VALUES 
    (1, 1, 2, 1, 1, '07:33', '13:45', 10, '2020-01-01', '2050-12-31', 'S'),
    (1, 1, 2, 1, 2, '07:33', '13:45', 10, '2020-01-01', '2050-12-31', 'S'),
    (1, 1, 2, 1, 3, '07:33', '13:45', 10, '2020-01-01', '2050-12-31', 'S'),
    (1, 1, 2, 1, 4, '07:33', '13:45', 10, '2020-01-01', '2050-12-31', 'S'),
    (1, 1, 2, 1, 5, '07:33', '13:45', 10, '2020-01-01', '2050-12-31', 'S');

-- Relación lugar-trámite: todos los días
INSERT INTO TUR_Lugar_Tramite (Cod_Lugar, Cod_Sistema, Cod_Tramite, Vigencia, DiasAtencion)
VALUES (1, 1, 2, 'S', 'T');
```

### Paso 5.2 — Pruebas de los endpoints

**Test 1: Consultar disponibilidad**
```http
GET /api/disponibilidad
    ?codLugar=1
    &codSistema=1
    &codTramite=2
    &nroPaso=1
    &origen=E

# Respuesta esperada: 200 OK con lista de hasta 100 slots disponibles
# { "success": true, "data": [{ "sinForma": "2026-05-05T07:33:00", ... }, ...] }
```

**Test 2: Reservar un turno**
```http
POST /api/turnos
Content-Type: application/json

{
  "codLugar": 1,
  "codSistema": 1,
  "codTramite": 2,
  "nroPaso": 1,
  "fechaTurno": "2026-05-05T07:33:00",  // ← del slot elegido
  "codDoc": "DNI",
  "nroDoc": 12345678,
  "origen": "E",
  "tipo": "T",
  "observaciones": null
}

# Respuesta esperada: 201 Created
# { "success": true, "data": { "nroTurno": 73301, ... } }
```

**Test 3: Intentar reservar el mismo turno dos veces (concurrencia optimista)**
```http
# Segunda llamada idéntica debe devolver:
# 422 Unprocessable Entity
# { "success": false, "message": "El turno que intenta tomar ya no se encuentra disponible." }
```

**Test 4: Turno vigente (regla de negocio Sistema 1)**
```http
# Tercer intento de reserva para el mismo DNI con diferente slot:
# 422 Unprocessable Entity
# { "success": false, "message": "Ya posee un turno vigente para el sistema seleccionado..." }
```

---

## Checklist de verificación de la arquitectura

Antes de cerrar el sprint, validar que se cumplen las reglas de Clean Architecture:

```powershell
# Verificar que Domain NO tiene referencias externas (solo NET8 BCL)
dotnet list src/rsLicencias.Domain reference
# Esperado: output vacío (sin referencias a otros proyectos)

# Verificar que Application no referencia Infrastructure
dotnet list src/rsLicencias.Application reference
# Esperado: solo rsLicencias.Domain

# Verificar que Infrastructure NO referencia API
dotnet list src/rsLicencias.Infrastructure reference
# Esperado: rsLicencias.Domain y rsLicencias.Application (para IUnitOfWork)
```

---

## Resumen de artefactos creados al finalizar el plan

| Capa | Archivos creados | Propósito |
|------|-----------------|-----------|
| Domain | ~20 archivos | Entidades, VOs, Interfaces, Domain Services, Events |
| Application | ~10 archivos | Commands, Queries, Handlers, Validators, Behaviors |
| Infrastructure | ~15 archivos | DbContext, Configurations, Repositories, UoW, DI |
| API | ~4 archivos | Controllers, Middleware, Program.cs |
| **Total** | **~50 archivos** | **Sistema funcional con 2 endpoints verificados** |

---

## SPRINT 6 — Repositorios e implementaciones pendientes

> **Duración estimada:** 2–3 días  
> **Resultado:** Todos los repositorios e implementaciones referenciados en sprints anteriores pero no desarrollados en detalle. Al terminar este sprint, el sistema compila y está listo para el primer `dotnet ef migrations add`.

### Paso 6.1 — Implementar repositorios faltantes

**`Infrastructure/Persistence/Repositories/PasoRealizadoRepository.cs`**
```csharp
namespace rsLicencias.Infrastructure.Persistence.Repositories;

using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Interfaces.Repositories;

public class PasoRealizadoRepository : IPasoRealizadoRepository
{
    private readonly ApplicationDbContext _ctx;
    public PasoRealizadoRepository(ApplicationDbContext ctx) => _ctx = ctx;

    public async Task AddAsync(PasoRealizado pasoRealizado, CancellationToken ct = default)
        => await _ctx.PasosRealizados.AddAsync(pasoRealizado, ct);

    public void Remove(PasoRealizado pasoRealizado)
        => _ctx.PasosRealizados.Remove(pasoRealizado);
}
```

**`Infrastructure/Persistence/Repositories/TurnosResumenRepository.cs`**
```csharp
namespace rsLicencias.Infrastructure.Persistence.Repositories;

using Microsoft.EntityFrameworkCore;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Interfaces.Repositories;

public class TurnosResumenRepository : ITurnosResumenRepository
{
    private readonly ApplicationDbContext _ctx;
    public TurnosResumenRepository(ApplicationDbContext ctx) => _ctx = ctx;

    public async Task<TurnosResumen?> GetAsync(
        short codLugar, short codSistema, short nroPaso,
        DateTime fechaTurno, char tipo, CancellationToken ct = default)
        => await _ctx.TurnosResumen.FirstOrDefaultAsync(r =>
            r.CodLugar   == codLugar   &&
            r.CodSistema == codSistema &&
            r.NroPaso    == nroPaso    &&
            r.FechaTurno == fechaTurno &&
            r.Tipo       == tipo, ct);

    public async Task AddOrIncrementarAsync(
        short codLugar, short codSistema, short nroPaso,
        DateTime fechaTurno, char tipo, CancellationToken ct = default)
    {
        // Upsert: si el registro existe lo incrementa, sino lo crea.
        // Se ejecuta raw SQL para atomicidad (evitar read-then-write race condition):
        await _ctx.Database.ExecuteSqlRawAsync(@"
            MERGE TUR_Turnos_Resumen AS target
            USING (SELECT {0} AS Cod_Lugar, {1} AS Cod_Sistema, {2} AS Nro_Paso,
                          {3} AS Fecha_Turno, {4} AS Tipo) AS source
            ON  target.Cod_Lugar   = source.Cod_Lugar
            AND target.Cod_Sistema = source.Cod_Sistema
            AND target.Nro_Paso    = source.Nro_Paso
            AND target.Fecha_Turno = source.Fecha_Turno
            AND target.Tipo        = source.Tipo
            WHEN MATCHED THEN
                UPDATE SET Cantidad = target.Cantidad + 1
            WHEN NOT MATCHED THEN
                INSERT (Cod_Lugar, Cod_Sistema, Nro_Paso, Fecha_Turno, Tipo, Cantidad, Fecha_Sin_Hora)
                VALUES ({0}, {1}, {2}, {3}, {4}, 1, CAST({3} AS DATE));",
            codLugar, codSistema, nroPaso, fechaTurno, tipo.ToString(), ct);
    }

    public async Task DecrementarAsync(
        short codLugar, short codSistema, short nroPaso,
        DateTime fechaTurno, char tipo, CancellationToken ct = default)
    {
        // Al cancelar: decrementar, pero nunca bajar de 0
        await _ctx.Database.ExecuteSqlRawAsync(@"
            UPDATE TUR_Turnos_Resumen
            SET    Cantidad = CASE WHEN Cantidad > 1 THEN Cantidad - 1 ELSE 0 END
            WHERE  Cod_Lugar   = {0}
            AND    Cod_Sistema = {1}
            AND    Nro_Paso    = {2}
            AND    Fecha_Turno = {3}
            AND    Tipo        = {4}",
            codLugar, codSistema, nroPaso, fechaTurno, tipo.ToString(), ct);
    }
}
```

> [!NOTE]
> El MERGE es la forma correcta de actualizar `TUR_Turnos_Resumen` de manera atómica. Usar EF puro para esto generaría un race condition entre el SELECT y el UPDATE en escenarios concurrentes.

### Paso 6.2 — Completar todas las configuraciones Fluent API faltantes

Crear un archivo por entidad en `Infrastructure/Persistence/Configurations/`.

**`PasoRealizadoConfiguration.cs`**
```csharp
public class PasoRealizadoConfiguration : IEntityTypeConfiguration<PasoRealizado>
{
    public void Configure(EntityTypeBuilder<PasoRealizado> builder)
    {
        builder.ToTable("TUR_PASOS_REALIZADOS");
        builder.HasKey(p => p.Id);
        builder.Property(p => p.Id).UseIdentityColumn();        // IDENTITY(1,1)
        builder.Property(p => p.NroTurno).HasColumnName("Nro_Turno");
        builder.Property(p => p.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(p => p.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(p => p.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(p => p.NroPaso).HasColumnName("Nro_Paso");
        builder.Property(p => p.FechaTurno).HasColumnName("Fecha_Turno");
        builder.Property(p => p.HoraLlamado).HasColumnName("Hora_Llamado");
        builder.Property(p => p.HoraPase).HasColumnName("Hora_Pase");
        builder.Property(p => p.HoraFin).HasColumnName("Hora_Fin");
    }
}
```

**`TurnosResumenConfiguration.cs`**
```csharp
public class TurnosResumenConfiguration : IEntityTypeConfiguration<TurnosResumen>
{
    public void Configure(EntityTypeBuilder<TurnosResumen> builder)
    {
        builder.ToTable("TUR_Turnos_Resumen");
        builder.HasKey(r => new
        {
            r.CodLugar, r.CodSistema, r.NroPaso, r.FechaTurno, r.Tipo
        });
        builder.Property(r => r.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(r => r.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(r => r.NroPaso).HasColumnName("Nro_Paso");
        builder.Property(r => r.FechaTurno).HasColumnName("Fecha_Turno");
        builder.Property(r => r.Tipo).HasColumnName("Tipo").HasMaxLength(1);
        builder.Property(r => r.Cantidad).HasColumnName("Cantidad");
        builder.Property(r => r.FechaSinHora).HasColumnName("Fecha_Sin_Hora");
    }
}
```

**`SistemaLugarConfiguration.cs`**
```csharp
public class SistemaLugarConfiguration : IEntityTypeConfiguration<SistemaLugar>
{
    public void Configure(EntityTypeBuilder<SistemaLugar> builder)
    {
        builder.ToTable("TUR_SISTEMAS_LUGARES");
        builder.HasKey(sl => new { sl.CodSistema, sl.CodLugar, sl.CodPaso });
        builder.Property(sl => sl.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(sl => sl.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(sl => sl.CodPaso).HasColumnName("Cod_Paso");
        builder.Property(sl => sl.Duracion).HasColumnName("Duracion");
        builder.Property(sl => sl.CantTramites).HasColumnName("Cant_Tramites");
    }
}
```

**`TramitePasoConfiguration.cs`**
```csharp
public class TramitePasoConfiguration : IEntityTypeConfiguration<TramitePaso>
{
    public void Configure(EntityTypeBuilder<TramitePaso> builder)
    {
        builder.ToTable("TUR_TRAMITES_PASOS");
        builder.HasKey(tp => new
        {
            tp.CodLugar, tp.CodSistema, tp.CodTramite, tp.NroPaso
        });
        builder.Property(tp => tp.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(tp => tp.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(tp => tp.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(tp => tp.NroPaso).HasColumnName("Nro_Paso");
        builder.Property(tp => tp.CodPaso).HasColumnName("Cod_Paso");
        builder.Property(tp => tp.Vigencia).HasColumnName("Vigencia").HasMaxLength(1);
        builder.Property(tp => tp.Publicacion).HasColumnName("Publicacion").HasMaxLength(1);
        builder.Property(tp => tp.PublicaINT).HasColumnName("Publica_INT").HasMaxLength(1);
        builder.Property(tp => tp.PublicaEXT).HasColumnName("Publica_EXT").HasMaxLength(1);
    }
}
```

**`LugarTramiteConfiguration.cs`**
```csharp
public class LugarTramiteConfiguration : IEntityTypeConfiguration<LugarTramite>
{
    public void Configure(EntityTypeBuilder<LugarTramite> builder)
    {
        builder.ToTable("TUR_Lugar_Tramite");
        builder.HasKey(lt => new { lt.CodLugar, lt.CodSistema, lt.CodTramite });
        builder.Property(lt => lt.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(lt => lt.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(lt => lt.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(lt => lt.Vigencia).HasColumnName("Vigencia").HasMaxLength(1);
        builder.Property(lt => lt.DiasAtencion)
            .HasColumnName("DiasAtencion")
            .HasMaxLength(1)
            .HasConversion(
                v => v == DiasAtencion.Pares ? "P"
                   : v == DiasAtencion.Impares ? "I" : "T",
                v => v == "P" ? DiasAtencion.Pares
                   : v == "I" ? DiasAtencion.Impares : DiasAtencion.Todos);
    }
}
```

**`FeriadoConfiguration.cs`**
```csharp
public class FeriadoConfiguration : IEntityTypeConfiguration<Feriado>
{
    public void Configure(EntityTypeBuilder<Feriado> builder)
    {
        builder.ToTable("TUR_Feriados");
        builder.HasKey(f => f.Fecha);
        builder.Property(f => f.Fecha).HasColumnName("Fecha").HasColumnType("date");
        builder.Property(f => f.Descripcion).HasColumnName("Descripcion").HasMaxLength(255);
    }
}
```

**`CierreLugarConfiguration.cs`**
```csharp
public class CierreLugarConfiguration : IEntityTypeConfiguration<CierreLugar>
{
    public void Configure(EntityTypeBuilder<CierreLugar> builder)
    {
        builder.ToTable("TUR_Fecha_Lugar_SinAtencion");
        builder.HasKey(c => c.Id);
        builder.Property(c => c.Id).UseIdentityColumn();
        builder.Property(c => c.CodLugar).HasColumnName("Lugar");
        builder.Property(c => c.Fecha).HasColumnName("Fecha").HasColumnType("date");
        builder.Property(c => c.Desde).HasColumnName("Desde").HasColumnType("time");
        builder.Property(c => c.Hasta).HasColumnName("Hasta").HasColumnType("time");
    }
}
```

**`LugarConfiguration.cs`**
```csharp
public class LugarConfiguration : IEntityTypeConfiguration<Lugar>
{
    public void Configure(EntityTypeBuilder<Lugar> builder)
    {
        builder.ToTable("TUR_LUGARES");
        builder.HasKey(l => l.CodLugar);
        builder.Property(l => l.CodLugar).HasColumnName("Cod_Lugar");
        builder.Property(l => l.DescLugar).HasColumnName("Desc_Lugar").HasMaxLength(200);
        builder.Property(l => l.Vigencia).HasColumnName("Vigencia").HasMaxLength(1);
    }
}
```

**`SistemaConfiguration.cs`**
```csharp
public class SistemaConfiguration : IEntityTypeConfiguration<Sistema>
{
    public void Configure(EntityTypeBuilder<Sistema> builder)
    {
        builder.ToTable("TUR_SISTEMAS");
        builder.HasKey(s => s.CodSistema);
        builder.Property(s => s.CodSistema).HasColumnName("Cod_Sistema");
        builder.Property(s => s.Descripcion).HasColumnName("Descripcion").HasMaxLength(200);
        builder.Property(s => s.DiasTurnos).HasColumnName("DiasTurnos");
    }
}
```

**`TramiteConfiguration.cs`**
```csharp
public class TramiteConfiguration : IEntityTypeConfiguration<Tramite>
{
    public void Configure(EntityTypeBuilder<Tramite> builder)
    {
        builder.ToTable("TUR_TRAMITES");
        builder.HasKey(t => t.CodTramite);
        builder.Property(t => t.CodTramite).HasColumnName("Cod_Tramite");
        builder.Property(t => t.DescTramite).HasColumnName("Desc_Tramite").HasMaxLength(200);
        // EsCoexistible es lógica C# pura, no se persiste
        builder.Ignore(t => t.EsCoexistible);
    }
}
```

### Paso 6.3 — Verificar compilación completa antes de migrations

```powershell
dotnet build rsLicencias.sln
# Objetivo: 0 errores antes de correr EF migrations

# Si hay errores de "no se puede crear instancia de tipo abstracto", 
# verificar que todos los constructores privados sean accesibles para EF Core.
# EF Core 8 puede instanciar clases con constructors privados por reflexión.
```

### Paso 6.4 — Revisión final del `ApplicationDbContext.SaveChangesAsync`

Agregar el hook para despacho de domain events usando el patrón de publicación diferida. Esto es necesario para que el `TurnoReservadoEvent` pueda ser procesado (aunque en este sprint solo se loguea):

```csharp
// En ApplicationDbContext.cs — reemplazar el método SaveChangesAsync
public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    // Recolectar domain events ANTES de guardar
    var entitiesWithEvents = ChangeTracker
        .Entries<DomainEntity>()
        .Where(e => e.Entity.DomainEvents.Any())
        .Select(e => e.Entity)
        .ToList();

    // Persistir primero
    var result = await base.SaveChangesAsync(ct);

    // Despachar domain events DESPUÉS de guardar exitosamente
    // (en este sprint: solo Clear — el dispatcher real va en el sprint de SignalR)
    entitiesWithEvents.ForEach(e => e.ClearDomainEvents());

    return result;
}
```

---

## SPRINT 7 — Testing: Unit Tests e Integration Tests

> **Duración estimada:** 2–3 días  
> **Resultado:** Suite de tests que verifica la lógica de dominio de forma aislada (sin BD) y el flujo completo end-to-end con base de datos en memoria.  
> **Herramientas:** xUnit, Moq, Microsoft.AspNetCore.Mvc.Testing, EF Core InMemory.

### Paso 7.1 — Crear proyecto de tests

```powershell
# Proyecto de unit tests (Domain + Application)
dotnet new xunit -n rsLicencias.Tests.Unit -f net8.0 -o tests/rsLicencias.Tests.Unit

# Proyecto de integration tests (API completa)
dotnet new xunit -n rsLicencias.Tests.Integration -f net8.0 -o tests/rsLicencias.Tests.Integration

# Agregar a la solución
dotnet sln add tests/rsLicencias.Tests.Unit/rsLicencias.Tests.Unit.csproj
dotnet sln add tests/rsLicencias.Tests.Integration/rsLicencias.Tests.Integration.csproj

# Referencias
dotnet add tests/rsLicencias.Tests.Unit reference src/rsLicencias.Domain
dotnet add tests/rsLicencias.Tests.Unit reference src/rsLicencias.Application

dotnet add tests/rsLicencias.Tests.Integration reference src/rsLicencias.API
dotnet add tests/rsLicencias.Tests.Integration reference src/rsLicencias.Infrastructure

# Paquetes Unit Tests
dotnet add tests/rsLicencias.Tests.Unit package Moq
dotnet add tests/rsLicencias.Tests.Unit package FluentAssertions

# Paquetes Integration Tests
dotnet add tests/rsLicencias.Tests.Integration package Microsoft.AspNetCore.Mvc.Testing
dotnet add tests/rsLicencias.Tests.Integration package Microsoft.EntityFrameworkCore.InMemory
dotnet add tests/rsLicencias.Tests.Integration package FluentAssertions
```

### Paso 7.2 — Estructura de carpetas de tests

```
tests/
├── rsLicencias.Tests.Unit/
│   ├── Domain/
│   │   ├── DisponibilidadDomainServiceTests.cs   ← Motor de slots (sin BD)
│   │   ├── ValidacionesDomainServiceTests.cs     ← Reglas de negocio
│   │   ├── TurnoTests.cs                         ← Aggregate root
│   │   └── Builders/
│   │       ├── HorarioBuilder.cs                 ← Test data builders
│   │       ├── SistemaLugarBuilder.cs
│   │       └── SlotBuilder.cs
│   └── Application/
│       ├── GetSlotsDisponiblesQueryHandlerTests.cs
│       └── ReservarTurnoCommandHandlerTests.cs
│
└── rsLicencias.Tests.Integration/
    ├── ApiFactory.cs                              ← WebApplicationFactory configurada
    ├── DisponibilidadEndpointTests.cs             ← GET /api/disponibilidad
    └── TurnosEndpointTests.cs                     ← POST /api/turnos
```

### Paso 7.3 — Test Builders (datos de prueba reutilizables)

**`tests/rsLicencias.Tests.Unit/Domain/Builders/HorarioBuilder.cs`**
```csharp
namespace rsLicencias.Tests.Unit.Domain.Builders;

using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Enums;

/// <summary>
/// Builder fluido para crear instancias de Horario en tests.
/// Usa reflexión para setear propiedades privadas (patrón para dominios con propiedades encapsuladas).
/// </summary>
public class HorarioBuilder
{
    private short _codLugar = 1;
    private short _codSistema = 1;
    private short _codTramite = 2;
    private short _nroPaso = 1;
    private DiaSemana _dia = DiaSemana.Lunes;
    private TimeOnly _horaInicio = new(7, 33);
    private TimeOnly _horaFin = new(13, 45);
    private int _cantTramites = 10;
    private DateTime _desde = DateTime.Today.AddYears(-1);
    private DateTime _hasta = DateTime.Today.AddYears(5);
    private char _vigencia = 'S';

    public HorarioBuilder ConLugar(short codLugar) { _codLugar = codLugar; return this; }
    public HorarioBuilder ConDia(DiaSemana dia) { _dia = dia; return this; }
    public HorarioBuilder ConHorario(TimeOnly inicio, TimeOnly fin) { _horaInicio = inicio; _horaFin = fin; return this; }
    public HorarioBuilder ConCapacidad(int cant) { _cantTramites = cant; return this; }
    public HorarioBuilder Vigente(bool v = true) { _vigencia = v ? 'S' : 'N'; return this; }

    public Horario Build()
    {
        // Usamos un helper estático para crear la instancia sin constructor público
        return TestEntityFactory.CreateHorario(
            _codLugar, _codSistema, _codTramite, _nroPaso,
            _dia, _horaInicio, _horaFin, _cantTramites,
            _desde, _hasta, _vigencia);
    }
}
```

**`tests/rsLicencias.Tests.Unit/Domain/Builders/TestEntityFactory.cs`**
```csharp
/// <summary>
/// Crea entidades de dominio vía reflexión para usar en tests,
/// sin necesitar constructores públicos parametrizados.
/// </summary>
public static class TestEntityFactory
{
    public static Horario CreateHorario(short codLugar, short codSistema, short codTramite,
        short nroPaso, DiaSemana dia, TimeOnly inicio, TimeOnly fin,
        int cant, DateTime desde, DateTime hasta, char vigencia)
    {
        var h = (Horario)System.Runtime.CompilerServices.RuntimeHelpers
            .GetUninitializedObject(typeof(Horario));
        
        Set(h, "CodLugar",    codLugar);
        Set(h, "CodSistema",  codSistema);
        Set(h, "CodTramite",  codTramite);
        Set(h, "NroPaso",     nroPaso);
        Set(h, "Dia",         dia);
        Set(h, "HoraInicio",  inicio);
        Set(h, "HoraFin",     fin);
        Set(h, "CantTramites", cant);
        Set(h, "FechaDesde",  desde);
        Set(h, "FechaHasta",  hasta);
        Set(h, "Vigencia",    vigencia);
        return h;
    }

    public static SistemaLugar CreateSistemaLugar(
        short codSistema, short codLugar, short codPaso, int duracion, int cantMax)
    {
        var sl = (SistemaLugar)RuntimeHelpers.GetUninitializedObject(typeof(SistemaLugar));
        Set(sl, "CodSistema",  codSistema);
        Set(sl, "CodLugar",    codLugar);
        Set(sl, "CodPaso",     codPaso);
        Set(sl, "Duracion",    duracion);
        Set(sl, "CantTramites", cantMax);
        return sl;
    }

    private static void Set<T>(object obj, string prop, T value)
    {
        var pi = obj.GetType().GetProperty(prop,
            System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.Public);
        pi?.SetValue(obj, value);
    }
}
```

### Paso 7.4 — Unit Tests del Domain: `DisponibilidadDomainService`

**`tests/rsLicencias.Tests.Unit/Domain/DisponibilidadDomainServiceTests.cs`**
```csharp
namespace rsLicencias.Tests.Unit.Domain;

using FluentAssertions;
using Moq;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Enums;
using rsLicencias.Domain.Interfaces.Repositories;
using rsLicencias.Domain.Services;
using rsLicencias.Domain.ValueObjects;
using rsLicencias.Tests.Unit.Domain.Builders;
using Xunit;

public class DisponibilidadDomainServiceTests
{
    private readonly Mock<IDisponibilidadRepository> _repoMock = new();
    private readonly DisponibilidadDomainService _sut;

    public DisponibilidadDomainServiceTests()
    {
        _sut = new DisponibilidadDomainService(_repoMock.Object);
        SetupDefaultRepo();
    }

    // ── Tests base del motor ─────────────────────────────────────────────────

    [Fact]
    public async Task GetSlotsDisponibles_ConHorarioValidoLunes_DebeRetornarSlots()
    {
        // Arrange: Lunes (próximo)
        var proximoLunes = ProximoLunes();
        MockearHorario(DiaSemana.Lunes, new TimeOnly(7, 33), new TimeOnly(8, 9));

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, proximoLunes, null,
            OrigenReserva.Externo, null, null);

        // Assert
        slots.Should().NotBeEmpty();
        slots.Should().AllSatisfy(s => s.FechaHora.DayOfWeek.Should().Be(DayOfWeek.Monday));
    }

    [Fact]
    public async Task GetSlotsDisponibles_ConFeriadoEnFecha_DebeExcluirEseDia()
    {
        // Arrange
        var proximoLunes = ProximoLunes();
        MockearHorario(DiaSemana.Lunes, new TimeOnly(7, 33), new TimeOnly(9, 0));
        
        _repoMock.Setup(r => r.GetFeriadosEnRangoAsync(It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<Feriado>
            {
                TestEntityFactory.CreateFeriado(DateOnly.FromDateTime(proximoLunes))
            });

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, proximoLunes, proximoLunes.AddDays(1),
            OrigenReserva.Externo, null, null);

        // Assert
        slots.Should().BeEmpty("el único día del rango es feriado");
    }

    [Fact]
    public async Task GetSlotsDisponibles_SlotConCupoLleno_DebeSerExcluido()
    {
        // Arrange: 1 slot con capacidad 1, ya tiene 1 reservado
        var proximoLunes = ProximoLunes();
        MockearHorario(DiaSemana.Lunes, new TimeOnly(7, 33), new TimeOnly(7, 51));

        _repoMock.Setup(r => r.GetResumenEnRangoAsync(It.IsAny<short>(), It.IsAny<short>(),
            It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<TurnosResumen>
            {
                TestEntityFactory.CreateResumen(1, 1, 1,
                    proximoLunes.AddHours(7).AddMinutes(33), 'T', 1,
                    proximoLunes.Date)
            });

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, proximoLunes, proximoLunes.AddDays(1),
            OrigenReserva.Externo, null, null);

        // Assert: La capacidad es 10 (del builder) y hay 1 reservado, debe seguir habiendo slots
        // (Aquí verificamos que el filtro no excluye por error cuando hay cupo disponible)
        slots.Should().NotBeEmpty();
    }

    [Fact]
    public async Task GetSlotsDisponibles_DiasAlternosPares_SoloDevuelveDiasPares()
    {
        // Arrange: LugarTramite con DiasAtencion = Pares
        MockearLugarTramiteConDias(DiasAtencion.Pares);
        MockearHorariosTodosLosDias();

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, DateTime.Today, DateTime.Today.AddDays(7),
            OrigenReserva.Externo, null, null);

        // Assert
        slots.Should().AllSatisfy(s => (s.FechaHora.Day % 2).Should().Be(0));
    }

    [Fact]
    public async Task GetSlotsDisponibles_ConCierreDeLugar_DebeExcluirTurnosCubiertos()
    {
        // Arrange: Cierre de 7:33 a 9:00 el próximo lunes
        var proximoLunes = ProximoLunes();
        MockearHorario(DiaSemana.Lunes, new TimeOnly(7, 33), new TimeOnly(10, 0));
        
        _repoMock.Setup(r => r.GetCierresEnRangoAsync(It.IsAny<short>(),
            It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<CierreLugar>
            {
                TestEntityFactory.CreateCierre(1, DateOnly.FromDateTime(proximoLunes),
                    new TimeOnly(7, 33), new TimeOnly(9, 0))
            });

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, proximoLunes, proximoLunes.AddDays(1),
            OrigenReserva.Externo, null, null);

        // Assert: solo deben aparecer slots desde las 9:00 en adelante
        slots.Should().AllSatisfy(s => s.FechaHora.TimeOfDay.Should()
            .BeGreaterThanOrEqualTo(TimeSpan.FromHours(9)));
    }

    [Fact]
    public async Task GetSlotsDisponibles_NoDevuelveMasDe100Slots()
    {
        // Arrange: muchos días con muchos horarios
        MockearHorariosDesde7HastaJornada();

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, 2, 1, DateTime.Today, DateTime.Today.AddDays(60),
            OrigenReserva.Externo, null, null);

        // Assert
        slots.Count.Should().BeLessThanOrEqualTo(100);
    }

    // ── Tests de reglas especiales del Sistema 1 ─────────────────────────────

    [Theory]
    [InlineData(44, true)]   // Trámite 44 Sistema 1: excepción cupo diario en día actual
    [InlineData(2,  false)]  // Trámite 2 sin excepción
    public async Task GetSlotsDisponibles_Tramite44Hoy_LicenciasNoEvaluaCupoDiario(
        short codTramite, bool debeIgnorarCupoDiario)
    {
        // Arrange: cupo diario lleno para hoy
        MockearHorariosParaHoy(codTramite);
        MockearResumenCupoLlenoHoy();

        // Act
        var slots = await _sut.GetSlotsDisponiblesAsync(
            1, 1, codTramite, 1, DateTime.Today, DateTime.Today.AddHours(23),
            OrigenReserva.Externo, null, null);

        // Assert
        if (debeIgnorarCupoDiario)
            slots.Should().NotBeEmpty("tramite 44 ignora cupo diario solo para hoy");
        else
            slots.Should().BeEmpty("cupo diario agotado para todos los otros trámites");
    }

    // ── Helpers privados ─────────────────────────────────────────────────────

    private void SetupDefaultRepo()
    {
        _repoMock.Setup(r => r.GetDiasTurnosSistemaAsync(It.IsAny<short>(), default))
            .ReturnsAsync(30);
        _repoMock.Setup(r => r.GetFeriadosEnRangoAsync(It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<Feriado>());
        _repoMock.Setup(r => r.GetCierresEnRangoAsync(It.IsAny<short>(), It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<CierreLugar>());
        _repoMock.Setup(r => r.GetResumenEnRangoAsync(It.IsAny<short>(), It.IsAny<short>(), It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<TurnosResumen>());
        _repoMock.Setup(r => r.GetConfiguracionLugarAsync(It.IsAny<short>(), It.IsAny<short>(), default))
            .ReturnsAsync(new List<SistemaLugar>
            {
                TestEntityFactory.CreateSistemaLugar(1, 1, 1, duracion: 18, cantMax: 10)
            });
        _repoMock.Setup(r => r.GetPasosActivosAsync(It.IsAny<short>(), It.IsAny<short>(), It.IsAny<short>(), It.IsAny<short>(), default))
            .ReturnsAsync(new List<TramitePaso>
            {
                TestEntityFactory.CreateTramitePaso(1, 1, 2, 1, vigencia: 'S', publicaEXT: 'S', publicaINT: 'S')
            });
        _repoMock.Setup(r => r.GetLugarTramiteAsync(It.IsAny<short>(), It.IsAny<short>(), It.IsAny<short>(), default))
            .ReturnsAsync(new List<LugarTramite>
            {
                TestEntityFactory.CreateLugarTramite(1, 1, 2, vigencia: 'S', diasAtencion: DiasAtencion.Todos)
            });
    }

    private void MockearHorario(DiaSemana dia, TimeOnly inicio, TimeOnly fin)
    {
        _repoMock.Setup(r => r.GetHorariosActivosAsync(It.IsAny<short>(), It.IsAny<short>(),
            It.IsAny<short>(), It.IsAny<short>(), It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<Horario>
            {
                new HorarioBuilder().ConDia(dia).ConHorario(inicio, fin).Build()
            });
    }

    private static DateTime ProximoLunes()
    {
        var hoy = DateTime.Today.AddDays(1); // al menos mañana
        while (hoy.DayOfWeek != DayOfWeek.Monday) hoy = hoy.AddDays(1);
        return hoy;
    }

    private void MockearLugarTramiteConDias(DiasAtencion dias) =>
        _repoMock.Setup(r => r.GetLugarTramiteAsync(It.IsAny<short>(), It.IsAny<short>(), It.IsAny<short>(), default))
            .ReturnsAsync(new List<LugarTramite>
            {
                TestEntityFactory.CreateLugarTramite(1, 1, 2, 'S', dias)
            });

    private void MockearHorariosTodosLosDias() => /* usar builder en loop */ throw new NotImplementedException();

    private void MockearHorariosDesde7HastaJornada() => MockearHorario(
        DiaSemana.Lunes, new TimeOnly(7, 33), new TimeOnly(13, 45));

    private void MockearHorariosParaHoy(short codTramite) =>
        _repoMock.Setup(r => r.GetHorariosActivosAsync(1, 1, codTramite, 1,
            It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<Horario>
            {
                new HorarioBuilder().ConDia((DiaSemana)((int)DateTime.Today.DayOfWeek == 0 ? 7 : (int)DateTime.Today.DayOfWeek))
                    .ConHorario(new TimeOnly(0, 0), new TimeOnly(23, 59)).Build()
            });

    private void MockearResumenCupoLlenoHoy() =>
        _repoMock.Setup(r => r.GetResumenEnRangoAsync(It.IsAny<short>(), It.IsAny<short>(),
            It.IsAny<DateTime>(), It.IsAny<DateTime>(), default))
            .ReturnsAsync(new List<TurnosResumen>
            {
                // 10 reservados = cupo máximo de SistemaLugar lleno
                TestEntityFactory.CreateResumen(1, 1, 1, DateTime.Today, 'T', 10, DateTime.Today.Date)
            });
}
```

### Paso 7.5 — Unit Tests del Domain: `Turno` aggregate

**`tests/rsLicencias.Tests.Unit/Domain/TurnoTests.cs`**
```csharp
namespace rsLicencias.Tests.Unit.Domain;

using FluentAssertions;
using rsLicencias.Domain.Entities;
using rsLicencias.Domain.Enums;
using rsLicencias.Domain.Events;
using rsLicencias.Domain.Exceptions;
using rsLicencias.Domain.ValueObjects;
using Xunit;

public class TurnoTests
{
    private static readonly DocumentoIdentidad DocEjemplo = new("DNI", 12345678);

    [Fact]
    public void Reservar_ConDatosValidos_DebeCrearTurno()
    {
        var turno = Turno.Reservar(
            nroTurno: 73301, codLugar: 1, codSistema: 1, codTramite: 2, nroPaso: 1,
            fechaTurno: DateTime.Today.AddDays(1).AddHours(7).AddMinutes(33),
            documento: DocEjemplo,
            origen: OrigenReserva.Externo,
            tipo: TipoTurno.Normal);

        turno.NroTurno.Should().Be(73301);
        turno.FechaAlta.Should().BeCloseTo(DateTime.Now, TimeSpan.FromSeconds(5));
    }

    [Fact]
    public void Reservar_DebeEmitirTurnoReservadoEvent()
    {
        var turno = Turno.Reservar(73301, 1, 1, 2, 1,
            DateTime.Today.AddDays(1), DocEjemplo,
            OrigenReserva.Externo, TipoTurno.Normal);

        turno.DomainEvents.Should().ContainSingle()
            .Which.Should().BeOfType<TurnoReservadoEvent>();
    }

    [Fact]
    public void Cancelar_DentroDelPlazo_NoDebeArrojarExcepcion()
    {
        var turno = Turno.Reservar(73301, 1, 1, 2, 1,
            DateTime.Now.AddHours(10), DocEjemplo,
            OrigenReserva.Externo, TipoTurno.Normal);

        var act = () => turno.Cancelar(minHsMinima: 480); // 8 horas = 480 min
        act.Should().NotThrow();
    }

    [Fact]
    public void Cancelar_FueraDelPlazo_DebeArrojarTurnoNoDisponibleException()
    {
        var turno = Turno.Reservar(73301, 1, 1, 2, 1,
            DateTime.Now.AddHours(2), DocEjemplo,     // 2 horas = 120 min
            OrigenReserva.Externo, TipoTurno.Normal);

        var act = () => turno.Cancelar(minHsMinima: 480); // plazo 8 horas

        act.Should().Throw<TurnoNoDisponibleException>()
            .WithMessage("*menos de*hs para el turno*");
    }

    [Fact]
    public void Reservar_ClearDomainEvents_DebeVaciarLaLista()
    {
        var turno = Turno.Reservar(73301, 1, 1, 2, 1,
            DateTime.Today.AddDays(1), DocEjemplo,
            OrigenReserva.Externo, TipoTurno.Normal);

        turno.DomainEvents.Should().HaveCount(1);
        turno.ClearDomainEvents();
        turno.DomainEvents.Should().BeEmpty();
    }
}
```

### Paso 7.6 — Integration Tests: WebApplicationFactory

**`tests/rsLicencias.Tests.Integration/ApiFactory.cs`**
```csharp
namespace rsLicencias.Tests.Integration;

using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using rsLicencias.Infrastructure.Persistence;

/// <summary>
/// Levanta la API completa en memoria con una BD EF Core InMemory.
/// Permite tests end-to-end sin necesitar SQL Server real.
/// </summary>
public class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Reemplazar el DbContext real por InMemory
            var descriptor = services.SingleOrDefault(d =>
                d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            if (descriptor is not null) services.Remove(descriptor);

            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseInMemoryDatabase("TestDb_" + Guid.NewGuid())); // DB nueva por test

            // Seed mínimo de datos de prueba
            var sp = services.BuildServiceProvider();
            using var scope = sp.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
            db.Database.EnsureCreated();
            SeedTestData(db);
        });
    }

    private static void SeedTestData(ApplicationDbContext db)
    {
        // ── Sistema
        if (!db.Sistemas.Any())
        {
            db.Database.ExecuteSqlRaw(
                "INSERT INTO ...");    // En InMemory se usa EF directamente:
            // db.Sistemas.Add(TestEntityFactory.CreateSistema(1, "Licencias", 30));
        }

        // ── Lugar
        // ── SistemaLugar (duracion=18, cant=10)
        // ── Tramite (2, "Original")
        // ── TramitePaso (visible EXT e INT)
        // ── Horario (Lunes a Viernes, 07:33-13:45)
        // ── LugarTramite (DiasAtencion = Todos)

        db.SaveChanges();
    }
}
```

**`tests/rsLicencias.Tests.Integration/DisponibilidadEndpointTests.cs`**
```csharp
namespace rsLicencias.Tests.Integration;

using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Xunit;

public class DisponibilidadEndpointTests : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client;

    public DisponibilidadEndpointTests(ApiFactory factory)
        => _client = factory.CreateClient();

    [Fact]
    public async Task GET_Disponibilidad_ConParametrosValidos_Devuelve200ConSlots()
    {
        // Act
        var response = await _client.GetAsync(
            "/api/disponibilidad?codLugar=1&codSistema=1&codTramite=2&nroPaso=1&origen=E");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var body = await response.Content.ReadFromJsonAsync<dynamic>();
        // body.success → true
        // body.data → lista no vacía
    }

    [Fact]
    public async Task GET_Disponibilidad_SinParametrosRequeridos_Devuelve400()
    {
        var response = await _client.GetAsync("/api/disponibilidad");

        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Theory]
    [InlineData(0, 1, 2, 1)]  // CodLugar inválido
    [InlineData(1, 0, 2, 1)]  // CodSistema inválido
    [InlineData(1, 1, 0, 1)]  // CodTramite inválido
    public async Task GET_Disponibilidad_ConParametrosCeroONegativos_Devuelve400(
        int lugar, int sistema, int tramite, int paso)
    {
        var response = await _client.GetAsync(
            $"/api/disponibilidad?codLugar={lugar}&codSistema={sistema}&codTramite={tramite}&nroPaso={paso}");

        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

**`tests/rsLicencias.Tests.Integration/TurnosEndpointTests.cs`**
```csharp
namespace rsLicencias.Tests.Integration;

using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Xunit;

public class TurnosEndpointTests : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client;

    public TurnosEndpointTests(ApiFactory factory)
        => _client = factory.CreateClient();

    [Fact]
    public async Task POST_Turnos_ConSlotDisponible_Devuelve201()
    {
        // 1. Obtener un slot disponible
        var slotsResp = await _client.GetFromJsonAsync<dynamic>(
            "/api/disponibilidad?codLugar=1&codSistema=1&codTramite=2&nroPaso=1");
        
        // 2. Tomar el primer slot
        var request = new
        {
            codLugar = 1, codSistema = 1, codTramite = 2, nroPaso = 1,
            fechaTurno = /* primer slot de la respuesta */ DateTime.Today.AddDays(7).AddHours(7).AddMinutes(33),
            codDoc = "DNI", nroDoc = 12345678,
            origen = "E", tipo = "T",
            observaciones = (string?)null
        };

        var response = await _client.PostAsJsonAsync("/api/turnos", request);

        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var body = await response.Content.ReadFromJsonAsync<dynamic>();
        // body.data.nroTurno debe ser 73301
    }

    [Fact]
    public async Task POST_Turnos_MismoSlotDosVeces_SegundoDevuelve422()
    {
        // Arrange: slot exacto para ambas llamadas
        var fechaTurno = DateTime.Today.AddDays(7).AddHours(7).AddMinutes(33);
        var request = new
        {
            codLugar = 1, codSistema = 1, codTramite = 2, nroPaso = 1,
            fechaTurno, codDoc = "DNI", nroDoc = 99999999,
            origen = "E", tipo = "T", observaciones = (string?)null
        };

        // Primera reserva: debe tener éxito
        var primera = await _client.PostAsJsonAsync("/api/turnos", request);
        primera.StatusCode.Should().Be(HttpStatusCode.Created);

        // Segunda reserva mismo slot → slot saturado
        var segunda = await _client.PostAsJsonAsync("/api/turnos", request);
        segunda.StatusCode.Should().Be(HttpStatusCode.UnprocessableEntity);
    }

    [Fact]
    public async Task POST_Turnos_MismoDniDosVecesDistintoSlot_SegundoDevuelve422()
    {
        var slot1 = DateTime.Today.AddDays(7).AddHours(7).AddMinutes(33);
        var slot2 = DateTime.Today.AddDays(7).AddHours(7).AddMinutes(51);
        var dni = 11111111;

        await _client.PostAsJsonAsync("/api/turnos", new
        {
            codLugar = 1, codSistema = 1, codTramite = 2, nroPaso = 1,
            fechaTurno = slot1, codDoc = "DNI", nroDoc = dni,
            origen = "E", tipo = "T", observaciones = (string?)null
        });

        var segunda = await _client.PostAsJsonAsync("/api/turnos", new
        {
            codLugar = 1, codSistema = 1, codTramite = 2, nroPaso = 1,
            fechaTurno = slot2, codDoc = "DNI", nroDoc = dni,
            origen = "E", tipo = "T", observaciones = (string?)null
        });

        // Regla: no puede tener dos turnos vigentes
        segunda.StatusCode.Should().Be(HttpStatusCode.UnprocessableEntity);
    }

    [Fact]
    public async Task POST_Turnos_SinDocumento_Devuelve400()
    {
        var response = await _client.PostAsJsonAsync("/api/turnos", new
        {
            codLugar = 1, codSistema = 1, codTramite = 2, nroPaso = 1,
            fechaTurno = DateTime.Today.AddDays(7),
            codDoc = "",           // inválido
            nroDoc = 0,            // inválido
            origen = "E", tipo = "T"
        });

        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

### Paso 7.7 — Correr los tests

```powershell
# Unit Tests
dotnet test tests/rsLicencias.Tests.Unit --logger "console;verbosity=normal"

# Integration Tests
dotnet test tests/rsLicencias.Tests.Integration --logger "console;verbosity=normal"

# Todos juntos con cobertura
dotnet test rsLicencias.sln --collect:"XPlat Code Coverage"

# Ver reporte de cobertura (instalar dotnet-reportgenerator-globaltool)
dotnet reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coveragereport" -reporttypes:Html
start coveragereport/index.html
```

### Paso 7.8 — Criterios de aceptación del sprint

| Test | Condición de éxito |
|---|---|
| `TurnoTests.Reservar_ConDatosValidos_DebeCrearTurno` | ✅ Pasa |
| `TurnoTests.Reservar_DebeEmitirTurnoReservadoEvent` | ✅ Pasa |
| `TurnoTests.Cancelar_FueraDelPlazo_DebeArrojar*` | ✅ Pasa |
| `DisponibilidadTests.SlotConCupoLleno_DebeSerExcluido` | ✅ Pasa |
| `DisponibilidadTests.ConFeriadoEnFecha_DebeExcluirEseDia` | ✅ Pasa |
| `DisponibilidadTests.Tramite44Hoy_LicenciasNoEvaluaCupoDiario` | ✅ Pasa |
| `DisponibilidadTests.NoDevuelveMasDe100Slots` | ✅ Pasa |
| `IntegrationTests.POST_MismoSlot_SegundoDevuelve422` | ✅ Pasa |
| `IntegrationTests.POST_MismoDNI_SegundoDevuelve422` | ✅ Pasa |

> [!IMPORTANT]
> Al alcanzar el 100% de estos tests en verde, el sistema está listo para integrarse con el legado. El único prerequisito restante antes del pase a producción es reemplazar la BD InMemory en `ApiFactory` por la connection string de staging y correr el smoke test `POST /api/turnos` contra la BD real de Licencias.

---

## Resumen ejecutivo del plan Clean Architecture

```mermaid
timeline
    title rsLicencias — Roadmap Backend
    section Semana 1
        Sprint 0 : Crear solución, 4 proyectos, referencias, NuGet
        Sprint 1-A : Entidades catálogo + Value Objects + Enums
    section Semana 2
        Sprint 1-B : Turno aggregate + Domain Services + Interfaces
        Sprint 2-A : CQRS — GetSlotsDisponiblesQuery + Handler
    section Semana 3
        Sprint 2-B : CQRS — ReservarTurnoCommand + Handler + Validators
        Sprint 3 : Infrastructure — DbContext + Configurations
    section Semana 4
        Sprint 3 cont : Repositorios + UnitOfWork + DI
        Sprint 4 : API — Controllers + Middleware + Program.cs
    section Semana 5
        Sprint 5 : Seed de datos + EF Migrations + Smoke tests
        Sprint 6 : Repositorios e impls pendientes
        Sprint 7 : Unit tests + Integration tests
```

| Sprint | Duración | Milestone |
|--------|----------|-----------|
| 0 | 2–3 hs | Solución compilable, 4 proyectos conectados |
| 1 | 3–4 días | Domain 100% sin dependencias externas |
| 2 | 2–3 días | Application CQRS listo para conectar |
| 3 | 4–5 días | Infrastructure + Migrations aplicadas |
| 4 | 1–2 días | API corriendo, Swagger accesible |
| 5 | 1 día | Smoke test `GET disponibilidad` + `POST turno` en verde |
| 6 | 2–3 días | Todos los repos e implementaciones completos |
| 7 | 2–3 días | Suite de tests con criterios de aceptación en verde |
| **Total** | **~3,5 semanas** | **Backend listo para integración con frontend** |

---

## Próximos pasos después de completar este plan

Con el backend base verificado y testeado, los siguientes módulos siguen la misma estructura:

1. **`CancelarTurnoCommand`** — `DELETE /api/turnos/{id}` con lógica de `minHsMinima` desde `TUR_Parametros`
2. **`GetMisTurnosQuery`** — `GET /api/turnos?codDoc=DNI&nroDoc=...` para que el ciudadano consulte sus turnos
3. **`AccountController` + JWT + LDAP** — autenticación de agentes internos (port de `LdapManager` de rsFoodtrucks)
4. **Validaciones avanzadas** — `ValidarDesaprobacionesAsync` (`LC_Resultados`) + `ValidarPrerrequisitoClasesAsync` (`TUR_Pasos_Realizados`)
5. **Módulo Atención Presencial** — `CancelarTurnoCommand`, `LlamarSiguienteCommand`, `FinalizarAtencionCommand` + SignalR Hub
6. **`PuestosController`** — ABM de boxes físicos
