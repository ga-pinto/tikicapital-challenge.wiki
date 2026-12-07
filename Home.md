# Wiki de TikiCapital

## README principal

### Arranque rápido

Ejecuta estos comandos desde la raíz del repositorio. Usa Python 3.12 o superior con SQLite 3.46 o superior para ejecutar la suite completa, y Node.js 22.12 o superior.

#### 1. Instalar dependencias

En PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements-dev.txt
.\.venv\Scripts\python.exe -c "import sqlite3; print(sqlite3.sqlite_version)"

npm.cmd --prefix frontend ci
npm.cmd --prefix frontend run build
```

En macOS o Linux, sustituye `.\.venv\Scripts\python.exe` por `.venv/bin/python` y `npm.cmd` por `npm`.

#### 2. Configurar el entorno local

Crea `.env` si todavía no existe y genera un pepper aleatorio si el valor está vacío. Conserva el mismo `PASSWORD_PEPPER` mientras uses la misma base. El archivo `.env` está excluido de Git.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }

@'
from pathlib import Path
from secrets import token_urlsafe

config = Path(".env")
lines = config.read_text(encoding="utf-8").splitlines()
if "PASSWORD_PEPPER=" in lines:
    index = lines.index("PASSWORD_PEPPER=")
    lines[index] = f"PASSWORD_PEPPER={token_urlsafe(32)}"
    config.write_text("\n".join(lines) + "\n", encoding="utf-8")
'@ | .\.venv\Scripts\python.exe -
```

En Bash, usa estos comandos para preparar `.env` y pega el valor generado en `PASSWORD_PEPPER` si está vacío.

```bash
test -f .env || cp .env.example .env
.venv/bin/python -c 'from secrets import token_urlsafe; print(token_urlsafe(32))'
```

#### 3. Cargar la demo y arrancar la aplicación

```powershell
.\.venv\Scripts\python.exe -m backend.seed
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --env-file .env --port 3000
```

Abre la [aplicación](http://127.0.0.1:3000/) o la [documentación de la API](http://127.0.0.1:3000/docs). La base del ejemplo se guarda en `data/tikicapital.sqlite3`.

La semilla imprime una sola vez las contraseñas locales de `ana.demo@example.test` y `bruno.demo@example.test`. Vuelve a ejecutarla para comprobar que conserva los datos. En el grupo **Plan de fin de semana**, Bruno puede liquidar a Ana un pago de **COP 3.000,00**.

Las dos cuentas demo se crean como `USER`. Para probar Insights, promueve una cuenta registrada desde la raíz y vuelve a cargar la aplicación.

```powershell
.\.venv\Scripts\python.exe -m backend.manage_admin ana.demo@example.test
```

#### 4. Ejecutar las pruebas

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Documentos del proyecto: [arquitectura](#arquitectura) y [plan de fases](#plan-de-fases).

### 01. Decisiones clave

Primero definí el alcance, la arquitectura y el plan por fases. Quería trabajar con un enfoque *AI-first*, así que dejé por escrito qué tenía que respetar la IA y cómo íbamos a comprobar cada avance. Eso implicó dedicar tiempo a mantener el plan al día y a revisar lo que se iba generando. [Plan de fases](#plan-de-fases)

Elegí un monolito modular con FastAPI en el backend y React con TypeScript en el frontend. Para el tamaño del reto, me permitía mantener separados los módulos de billetera, grupos y administración y probarlos en una sola aplicación. El stack tenía documentación y ejemplos que podía usar para revisar las sugerencias de la IA. FastAPI también me dio la documentación OpenAPI para probar las rutas desde `/docs`. [Arquitectura](#arquitectura)

Elegí SQLite para poder ejecutar todo en local sin configurar otro servidor. PostgreSQL habría añadido preparación y operación. Acepté que SQLite admite un solo escritor por archivo y que las escrituras se ponen en fila cuando coinciden. [Conexiones y transacciones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py)

### 02. Integridad del dinero

Guardé el dinero como centavos enteros para evitar errores de punto flotante. Al transferir, el backend abre una transacción con `BEGIN IMMEDIATE` antes de consultar las billeteras. Un trigger comprueba los fondos y aplica el débito y el crédito al insertar el movimiento. Si falla un paso, el `ROLLBACK` revierte la operación completa. El historial queda protegido contra cambios y borrados. [Esquema contable](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) · [Transacciones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py)

Un envío también puede quedar confirmado aunque el cliente pierda la respuesta. Si el cliente reintenta con la misma `Idempotency-Key` y los mismos datos, recibe el movimiento original. Si reutiliza la clave con datos distintos, la API responde `409`. Esa protección depende de que el cliente conserve la clave. En el navegador actual queda en memoria mientras la página siga abierta. [Registro de movimientos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py) · [Cliente HTTP](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/api.ts)

Probé el flujo en la aplicación, revisé `/docs` y ejecuté las 43 pruebas. La suite cubre dos transferencias que compiten por el mismo saldo, un fallo después del débito, reintentos y la suma exacta de cuotas en un gasto de grupo. Pydantic valida tipos y rangos en la API. Las consultas enlazan los datos como parámetros de SQLite, separados del texto SQL. [Pruebas de billetera](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_wallet.py) · [Pruebas de grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_groups.py)

### 03. Alcance

Dejé fuera los pagos reales, la conexión a servicios bancarios y el despliegue en la nube. Quería concentrarme en los movimientos internos y en poder probarlos en mi máquina. El ledger guarda una fila por movimiento con la cuenta de origen y la de destino. Un libro contable formal con cuentas contables y asientos separados quedó fuera del alcance. [Arquitectura](#arquitectura)

La aplicación usa sesiones de ocho horas que se pueden revocar al cerrar sesión. Distingue los roles `USER` y `ADMIN`, y la promoción se hace localmente. Dejé fuera la separación obligatoria entre cuentas administrativas y de uso diario, así como la delegación de permisos dentro de un grupo. Hoy quien crea el grupo es quien puede añadir participantes. [Gestión de roles](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/manage_admin.py) · [Grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py)

### 04. Qué haría distinto con más tiempo

Empezaría por medir cómo responde SQLite cuando aumenta la concurrencia y por ampliar las pruebas de casos borde. Si la espera por el bloqueo se vuelve un límite, evaluaría PostgreSQL y repetiría las pruebas de sobregiro, reintento y reversión sobre esa base.

También separaría las cuentas de administración de las cuentas de uso diario y permitiría al creador del grupo delegar tareas concretas, como añadir participantes. Cada persona seguiría confirmando los pagos que salen de su propia billetera.

### 05. Qué no sé

Todavía no sé cómo diseñaría y probaría una integración con una pasarela real. Me falta entender cómo confirmar el pago con el proveedor y cómo cuadrar el saldo si la respuesta se pierde o llega más de una vez. Tampoco sé cuánta carga concurrente sostenida aguanta esta implementación. Las pruebas me dan evidencia de integridad en escenarios concretos y me falta medir la capacidad.

### 06. Supuestos

- Trabajé con una sola moneda, COP, y con recargas simuladas. Eso me permitió probar los flujos completos con cuentas de prueba.
- Para enviar dinero asumí que el destinatario ya está registrado y que su correo basta para identificarlo dentro de la app. Las transferencias a la propia cuenta y los saldos negativos se rechazan como reglas de negocio.
- En los grupos asumí que quien registra un gasto ya lo pagó. El registro refleja una deuda entre los participantes y el dinero se mueve cuando alguien confirma la liquidación.
- Partí de un uso local con poca concurrencia. Con esa premisa elegí SQLite y dejé la medición de carga sostenida para más adelante.

### 07. Uso de IA

Usé Gemini durante la planeación para ordenar los lineamientos del reto. Yo decidí las funcionalidades, el alcance y cómo quería organizar el proyecto. Con Codex fui implementando y probando por fases en un entorno separado. La IA generó buena parte del código y yo revisé el comportamiento, probé la app y pedí correcciones cuando algo quedaba distinto de lo que esperaba.

Un error concreto fue que Codex dejó `3_000` dentro de un `SELECT` en la prueba de inmutabilidad del historial. Detecté el literal en la consulta y pedí cambiarlo a `3000`. El separador es válido en Python. SQLite lo acepta en SQL desde la versión 3.46. En una versión anterior, la prueba se detiene antes de llegar al trigger. Después del cambio pasaron las 43 pruebas y comprobamos los tres casos de inmutabilidad con SQLite 3.44.2. [Prueba de inmutabilidad](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_db.py) · [Registro de compatibilidad](#plan-de-fases)

### 08. Aprendizajes

Aprendí cómo combinar un *salt* distinto por cada hash de contraseña con un *pepper* secreto guardado fuera de la base. También entendí por qué conviene probar las migraciones con datos existentes. Al migrar una base anterior puedo comprobar que se conservan las cuentas, los saldos y el historial. [Autenticación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Migraciones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py)

Me llevo la utilidad de trabajar en un entorno separado y por fases. El caso de `3_000` me mostró que una prueba puede fallar por el entorno antes de llegar a la regla que quiero verificar. Quiero seguir practicando cómo diseñar casos borde y comprobar que las pruebas fallan por la razón que espero.

---

## Arquitectura

> Consulta este documento antes de diseñar modelos o servicios. Registra en los ADR cualquier cambio de diseño con su justificación y costo, y deja constancia en la bitácora técnica.

### 1. Visión general

TikiCapital es un monolito modular local. FastAPI valida las solicitudes con Pydantic y accede a un archivo SQLite mediante el módulo `sqlite3` de Python. La interfaz React usa TypeScript y Vite. La API organiza el trabajo en autenticación, billetera, grupos y administración bajo `/api/auth`, `/api/accounts`, `/api/transfers`, `/api/groups` y `/api/admin`. [Punto de entrada](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py)

~~~mermaid
flowchart LR
    U["Usuario o administrador"] --> UI["React + TypeScript"]
    UI -->|"fetch /api"| APP["FastAPI"]
    APP --> AUTH["Autenticación y roles"]
    APP --> W["Billetera P2P"]
    APP --> G["Grupos y liquidación"]
    APP --> A["Admin e Insights"]
    G -->|"registro de liquidación"| W
    AUTH --> DB["Database · sqlite3"]
    W --> DB
    G --> DB
    A --> DB
    DB --> S["Archivo SQLite WAL y triggers"]
    O["Operador local"] --> CLI["CLI de roles y semilla"]
    CLI --> DB
~~~

### 2. Requerimientos implementados

#### Funcionales

- **Núcleo P2P.** Registro con billetera en cero, inicio y cierre de sesión, recarga simulada, transferencia entre cuentas por correo y consulta de saldo e historial con nota y contraparte. [Autenticación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Billetera](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py)
- **Grupos y gastos compartidos.** Crear y consultar grupos, agregar usuarios registrados como creador, registrar un gasto ya pagado, repartirlo de forma equitativa o personalizada, ver balances y confirmar una liquidación desde la billetera. [Grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py)
- **Administración.** El perfil `ADMIN` puede consultar movimientos del sistema, métricas por día u hora y conciliación global. La gestión del rol se hace mediante un comando local. Las consultas administrativas son de solo lectura. [Admin](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/admin.py) · [Comando de roles](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/manage_admin.py) · [Vista Insights](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/Insights.tsx)

#### No funcionales

- **Integridad contable.** Montos y saldos en centavos enteros, saldo dentro de sus límites, ledger inmutable mediante triggers y reconciliación de cada billetera con sus movimientos.
- **Atomicidad y concurrencia.** Escritor único de SQLite con `BEGIN IMMEDIATE` antes de validar saldo o deuda. Inserción del movimiento, débito y crédito dentro del mismo `COMMIT`, con `ROLLBACK` si hay un fallo.
- **Credenciales y permisos.** Argon2id con salt aleatorio, HMAC-SHA-256 con pepper del entorno, sesiones Bearer revocables y comprobación del rol vigente y de la membresía en el servidor.
- **Ejecución local.** La aplicación y SQLite funcionan desde la máquina del operador. Las recargas son simuladas y el flujo de dinero prescinde de nube, pasarelas y servicios bancarios. [Esquema](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) · [Transacciones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py) · [Punto de entrada](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py)

### 3. Organización y patrones observados

| Ruta | Responsabilidad |
| --- | --- |
| [`backend/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/backend) | Punto de entrada y módulos HTTP por dominio: `auth.py`, `wallet.py`, `groups.py` y `admin.py`. Los modelos Pydantic viven junto a sus rutas y las consultas SQL junto a la regla que las usa. |
| [`backend/db.py`](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py), [`schema.sql`](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) y [`migrations/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/backend/migrations) | Conexión, límites de las transacciones, esquema inicial y evolución versionada. |
| [`backend/seed.py`](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/seed.py) y [`manage_admin.py`](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/manage_admin.py) | Comandos locales para cargar una demo y gestionar roles de cuentas registradas. |
| [`backend/tests/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/backend/tests) | Pruebas de esquema, autenticación, billetera, grupos y admin con bases temporales y el cliente de pruebas de FastAPI. |
| [`frontend/src/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/frontend/src) | Pantallas de autenticación, billetera, grupos e Insights, componentes compartidos y cliente HTTP. Las vistas cargan y presentan el estado de la API. |
| [`frontend/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/frontend) | Entrada web y configuración de TypeScript, Vite y dependencias. |
| [`docs/`](https://github.com/ga-pinto/tikicapital-challenge/tree/main/docs) | Plan y arquitectura. Las reglas de trabajo siguen en [`AGENTS.md`](https://github.com/ga-pinto/tikicapital-challenge/blob/main/AGENTS.md). |

- **Monolito modular.** Un único punto de entrada monta routers por dominio sobre una base. Es una separación por responsabilidades dentro del mismo despliegue.
- **Inyección de dependencias de FastAPI.** `Depends` resuelve la conexión lógica a la base, la sesión autenticada y el rol administrativo. La factoría `create_app()` permite que las pruebas proporcionen ruta de base y pepper propios. [Servidor](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py) · [Dependencias](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py)
- **Gestores de contexto para persistencia.** `Database.read()` y `Database.write()` delimitan lectura y escritura. `record_movement()` es una función de servicio compartida por billetera y grupos, y delega la aplicación de saldos a triggers. [Persistencia](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py) · [Registro del ledger](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py)
- **Composición de componentes y hooks.** React reutiliza `Modal`, el cliente `api()` y, dentro de Insights, el hook `useReport` para cargar reportes. [Modal](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/Modal.tsx) · [Cliente](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/api.ts) · [Insights](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/Insights.tsx)

Patrones ausentes en el código actual: ORM, repositorios por entidad, MVC formal, event sourcing, CQRS con almacenes separados, bus de eventos y outbox. La fila del ledger registra origen y destino del movimiento. No existe un libro mayor de doble entrada con un asiento por lado y un catálogo de cuentas.

### 4. Flujos financieros

#### Transferencia P2P

~~~mermaid
sequenceDiagram
    actor P as Persona
    participant UI as Billetera React
    participant API as FastAPI
    participant DB as SQLite
    P->>UI: Ingresa monto, destinatario y nota
    UI->>API: POST /api/transfers con Bearer e Idempotency-Key
    API->>API: Valida sesión, correo y centavos
    API->>DB: BEGIN IMMEDIATE y consulta origen y destino
    alt Destino inválido o misma cuenta
        API->>DB: ROLLBACK
        API-->>UI: Error de destino
    else Billeteras válidas
        API->>DB: Busca referencia y registra el movimiento si es nuevo
        alt Referencia idéntica
            DB-->>API: Movimiento previo
            API->>DB: COMMIT sin cambios al saldo
            API-->>UI: Movimiento original
        else Movimiento nuevo válido
            DB->>DB: Trigger valida fondos y capacidad, aplica débito y crédito
            API->>DB: COMMIT
            API-->>UI: Movimiento confirmado
        else Fondos insuficientes, conflicto de clave u otro fallo
            API->>DB: ROLLBACK
            API-->>UI: Error
        end
    end
~~~

#### Gasto de grupo y liquidación

~~~mermaid
flowchart TD
    P["Miembro registra un gasto ya pagado"] --> V["Valida membresía y distribución exacta"]
    V --> W["En una escritura guarda gasto y cuotas"]
    W --> N["Calcula neto por miembro y sugiere liquidaciones"]
    N --> C["Deudor confirma destinatario e importe"]
    C --> B["BEGIN IMMEDIATE"]
    B --> R{"¿Ya existe la referencia?"}
    R -->|Sí| M{"¿Coinciden los parámetros?"}
    M -->|Sí| I["Devuelve el movimiento previo"]
    M -->|No| X["ROLLBACK"]
    R -->|No| S["Revalida deuda y crédito pendientes"]
    S --> T["Inserta GROUP_SETTLEMENT vinculado al grupo"]
    T --> F["Trigger comprueba fondos y aplica ambos saldos"]
    F --> K["COMMIT: historial y netos reflejan el pago"]
    S -->|Error| X
    T -->|Error| X
    F -->|Error| X
~~~

El registro del gasto modifica la deuda del grupo. La liquidación es el paso que mueve saldo de billetera. [Registro y liquidación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py)

### 5. CRUD, validación y transacciones

| Dominio | Operaciones efectivas y controles |
| --- | --- |
| Usuarios y cuentas | El registro valida correo, nombre y contraseña. Inserta usuario, cuenta en cero y sesión en una escritura. El esquema exige correo único y una cuenta por usuario. El registro público rechaza campos extra, incluido `role`. |
| Sesiones | Iniciar sesión verifica el hash y emite un token opaco. Consultar perfil o una ruta protegida exige digest vigente. Cerrar sesión borra ese digest. |
| Ledger | Las rutas de recarga, transferencia y liquidación anexan movimientos. El monto debe ser positivo y estar dentro del máximo. El `CHECK` distingue recarga, transferencia y liquidación, e impide transferencias a la misma cuenta. Los triggers bloquean edición, borrado y reemplazo vía las conexiones de la aplicación. El historial personal muestra solo movimientos de la billetera autenticada. |
| Grupos | La API permite alta y consulta de grupos, miembros y gastos. Restringe acceso por membresía y altas de miembros por creador. Valida participantes únicos, pertenencia y suma de cuotas en el servicio. Las claves compuestas enlazan pagador, grupo, gasto y miembros. |
| Administración | Las rutas de Insights consultan datos y contrastan saldos. El comando local de roles actualiza el permiso de una cuenta existente mediante SQL parametrizado. |

Los parámetros de usuario se enlazan a consultas SQL. Para campos como el orden del listado administrativo, las opciones se limitan a valores predefinidos. El esquema usa tablas STRICT, claves foráneas, índices únicos y restricciones `CHECK`. `Database.write()` confirma con `COMMIT` tras la operación completa y ejecuta `ROLLBACK` ante una excepción. `Database.read()` abre una transacción con `query_only=ON`; el resumen administrativo usa esa misma instantánea para la métrica y la reconciliación. [Persistencia](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py) · [Esquema](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) · [Admin](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/admin.py)

La API carece de edición o eliminación pública de cuentas, movimientos, gastos y grupos. Tampoco hay una ruta de reversión contable. Cada transferencia se conserva como un registro con ambas cuentas.

### 6. Decisiones arquitectónicas

#### ADR-001 — FastAPI y React con TypeScript

Python y FastAPI permiten expresar las reglas de negocio y validar la frontera HTTP con Pydantic, además de generar OpenAPI a partir de las rutas. TypeScript tipa las respuestas que consume el cliente y React separa vistas, formularios y diálogos reutilizables. Vite compila los recursos que sirve FastAPI. Mantener Python y Node añade dos cadenas de herramientas y los tipos del cliente deben mantenerse alineados con el API. Un solo proceso y una base local simplifican la instalación y las pruebas de punta a punta. [Autenticación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Billetera](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py) · [Grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py) · [Cliente HTTP](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/api.ts)

#### ADR-002 — Persistencia SQLite y concurrencia

- SQLite usa WAL para permitir lecturas mientras hay un escritor. Cada conexión activa `foreign_keys=ON`, `recursive_triggers=ON` y `synchronous=FULL`. Las migraciones pendientes se aplican dentro de una escritura atómica y avanzan `PRAGMA user_version`. [Conexiones y migraciones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py)
- Las escrituras adquieren el bloqueo con `BEGIN IMMEDIATE` antes de consultar saldo o deuda. SQLite permite un escritor a la vez para toda la base. El bloqueo cubre desde las verificaciones hasta el `COMMIT` o `ROLLBACK`. Las consultas usan una transacción de solo lectura para obtener una vista consistente. [Límites de transacción](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/db.py)
- El costo de la serialización es la espera bajo contención. La conexión configura un tiempo de espera de diez segundos. Si SQLite devuelve `SQLITE_BUSY`, la API responde HTTP 503 con `Retry-After: 1`. [Manejo de errores](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py)

#### ADR-003 — Centavos enteros y ledger inmutable

- Se usa COP y cada monto individual se guarda como entero en centavos. Las tablas `STRICT` y los `CHECK` acotan el saldo entre 0 y 9.000.000.000.000 centavos. Ese máximo permite enviar los importes individuales como números enteros exactos en JSON. [Restricciones del esquema](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql)
- Una fila de `transactions` representa los dos lados de una transferencia. El trigger verifica fondos, capacidad en destino y orden de aplicación antes de actualizar las billeteras. Si falla una actualización, se revierte el movimiento completo. La recarga simulada registra el destino y usa un origen nulo para representar la entrada de fondos al sistema. [Trigger contable](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql)
- El saldo persistido agiliza la consulta y puede reconciliarse como entradas menos salidas de su cuenta. Cada cambio debe aplicar un movimiento posterior al `last_transaction_id` de la billetera. Los triggers protegen la inmutabilidad del historial y comprueban la correspondencia entre el movimiento y el nuevo saldo. Mantener saldo e historial requiere actualizar ambos dentro de la misma transacción. [Esquema contable](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) · [Pruebas de integridad](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_db.py)

#### ADR-004 — Contraseñas y sesiones revocables

- El backend aplica HMAC-SHA-256 a la contraseña con `PASSWORD_PEPPER` del entorno antes de pasarla a Argon2id. Argon2id genera un salt aleatorio por hash. El pepper queda fuera de SQLite y el arranque exige al menos 32 bytes. Para volver a verificar las contraseñas existentes, el backend necesita el mismo pepper con el que se registraron. [Credenciales](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Configuración de arranque](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py)
- El registro crea usuario, billetera en cero y sesión dentro de una transacción. El token Bearer se genera con 32 bytes aleatorios y vence a las ocho horas. SQLite guarda su digest SHA-256. Cada solicitud autenticada consulta el digest y su vencimiento. Cerrar sesión elimina la fila y emitir otra sesión depura las vencidas. Las respuestas de registro, inicio de sesión y perfil usan `Cache-Control: no-store`. La revocación inmediata de solicitudes futuras requiere una consulta por solicitud. El salt evita que dos contraseñas iguales compartan hash. El pepper dificulta verificar contraseñas con una copia aislada de la base. Argon2id impone un costo de memoria y CPU en cada verificación, y conservar el pepper pasa a ser parte de la operación local. [Sesiones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Migración](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/migrations/002_sessions.sql) · [Pruebas](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_auth.py)
- Registro y búsquedas de destinatarios comparten la normalización de correo. Las respuestas de validación conservan únicamente la ubicación, el tipo y el mensaje del error para evitar devolver el dato enviado. [Normalización](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Validación HTTP](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py)

#### ADR-005 — Gastos y movimientos de billetera

Solo el creador incorpora usuarios registrados a su grupo. Un miembro registra un gasto que declara haber pagado y la aplicación crea sus cuotas en una sola escritura. La declaración modifica el balance neto del grupo. Una liquidación posterior reutiliza el registro de movimientos de la billetera y guarda el `group_id` y una nota en el historial. El vínculo corresponde al grupo porque el neto puede combinar varios gastos. [Flujos de grupo](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py) · [Historial](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py)

#### ADR-006 — Reparto exacto y liquidación por balance neto

- El reparto equitativo usa `divmod(total_cents, cantidad_de_participantes)` y asigna un centavo de residuo por ID ascendente. Una cuota puede ser cero si el gasto tiene menos centavos que participantes. En el reparto personalizado, la API exige participantes únicos del grupo y una suma igual al total. Las claves foráneas compuestas también vinculan pagador, gasto y cuotas con su grupo. [Reparto](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py) · [Claves foráneas](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql)
- El neto de cada miembro suma gastos pagados y liquidaciones enviadas, y resta cuotas y liquidaciones recibidas. Se calcula a partir de los registros dentro de la transacción con enteros de Python. Como el acumulado puede exceder el rango entero seguro de JavaScript, los netos y los importes sugeridos viajan como cadenas de centavos. Derivarlos de los registros evita mantener un segundo saldo, a cambio de recorrer los movimientos del grupo. [Cálculo de balances](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py)
- Las sugerencias emparejan deudores y acreedores en orden ascendente por ID. El método es reproducible y puede requerir más pagos que un optimizador global. Para una liquidación nueva, la API verifica que el importe esté dentro de la deuda del emisor y del crédito pendiente del destinatario. La verificación y el movimiento de billeteras ocurren en la misma transacción que comprueba fondos y capacidad en destino. [Sugerencias y liquidación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py) · [Pruebas de grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_groups.py)

#### ADR-007 — Reintentos de operaciones monetarias

Recargas, transferencias y liquidaciones aceptan `Idempotency-Key`. Cuando se envía una clave, la referencia del movimiento se deriva con SHA-256 del ID de usuario y la clave. El alcance es el usuario y abarca los tres tipos de operación. Una repetición con los mismos parámetros devuelve el movimiento registrado, incluso si su estado actual ya impediría ejecutarlo. Reutilizar una clave para una operación distinta da HTTP 409 al comprobar el movimiento previo. Las solicitudes sin clave reciben una referencia nueva. La garantía requiere conservar la clave y reenviar el mismo contenido. [Registro de movimientos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/wallet.py) · [Liquidación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/groups.py) · [Pruebas de reintentos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_wallet.py)

#### ADR-008 — Cliente local y manejo de datos

- Cuando existe `frontend/dist/index.html`, FastAPI sirve la interfaz en `/` y los archivos compilados en `/assets`, en el mismo origen que la API. El archivo `frontend/public/favicon.ico` se copia durante la compilación y FastAPI lo ofrece en `/favicon.ico` si está presente. En desarrollo, Vite reenvía `/api` a `127.0.0.1:8765`. Esto permite usar una sola configuración de rutas de API en el cliente. [Servidor](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/main.py) · [Proxy de desarrollo](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/vite.config.ts)
- El cliente guarda el token Bearer en `sessionStorage`, por lo que una recarga en la misma pestaña conserva la sesión mientras siga vigente. Al recibir HTTP 401 en una solicitud autenticada o al cerrar sesión, elimina el token de esa pestaña. La clave de idempotencia vive en la memoria de la página y se conserva ante errores de red o del servidor para repetir una solicitud idéntica. Una recarga de la página inicia esa memoria de nuevo. [Sesión de la interfaz](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/App.tsx) · [Solicitudes HTTP](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/api.ts)
- La conversión de importes usa `BigInt` para mantener exactitud entre pesos y centavos. Al liquidar, la interfaz muestra destinatario y monto antes de confirmar. Si una sugerencia supera el máximo por operación, la interfaz propone una liquidación parcial de hasta ese máximo. [Conversión de importes](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/api.ts) · [Confirmación de liquidación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/Groups.tsx)

- La vista de billetera consulta saldo y los cinco movimientos recientes al confirmar una operación, al actualizar manualmente y cada cinco segundos mientras la página está visible. Al volver a la pestaña consulta de nuevo. Un contador de lectura impide que una respuesta atrasada sobrescriba datos de una lectura posterior. El historial completo usa un diálogo con páginas de 30 y el cursor `before_id` del endpoint existente. [Billetera](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/Wallet.tsx) · [Historial](https://github.com/ga-pinto/tikicapital-challenge/blob/main/frontend/src/WalletHistory.tsx)

#### ADR-009 — Acceso administrativo y análisis del ledger

- La migración 003 añade `users.role` con valores `USER` y `ADMIN`, valor predeterminado `USER` y una restricción `CHECK`. Aplica el valor predeterminado a los usuarios existentes y conserva sus saldos, movimientos y sesiones. El registro público rechaza el campo `role`. Solo un operador local con acceso a SQLite cambia el rol mediante el comando de gestión. El costo es que la administración de roles requiere acceso a la máquina. [Migración de roles](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/migrations/003_admin.sql) · [Comando local](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/manage_admin.py)
- La dependencia del router autentica la sesión y lee el rol vigente de SQLite en cada solicitud. La API devuelve HTTP 401 si falta una sesión válida y 403 si el rol es `USER`. La interfaz muestra Insights a partir del perfil autenticado, mientras que la autorización efectiva vive en el backend. Las respuestas exitosas usan `Cache-Control: no-store`. [Autorización](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/auth.py) · [Router](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/admin.py)
- Las consultas reutilizan `transactions`. Una transferencia cuenta como una operación y su importe se suma una vez al volumen. Para evitar desbordes de SQLite y de los enteros seguros de JavaScript, Python acumula los montos como enteros y la API devuelve los agregados monetarios como cadenas de centavos. El ticket promedio se redondea al centavo más cercano, con los empates hacia arriba. El volumen y el conteo permiten reconstruir el cociente exacto. Para un grupo de cero operaciones, el ticket es `null`.
- La reconciliación compara cada saldo actual con entradas menos salidas de la billetera en todo el ledger. Sigue siendo global cuando se filtra el resumen. Las métricas y la reconciliación del resumen se calculan bajo la misma vista de lectura de SQLite. Un índice por fecha e ID ayuda al filtrado temporal y a ordenar el listado. Leer los registros y reconciliar bajo demanda mantiene simple la escritura contable, a cambio de recorrer el ledger completo al reconciliar. [Consultas y reconciliación](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/admin.py) · [Pruebas administrativas](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_admin.py)

##### Contrato de consultas administrativas

Los tres endpoints aceptan `date_from` y `date_to` (días ISO inclusivos), `hour_from` y `hour_to` (horas 0–23 inclusivas), `type`, `account_id` (origen o destino), `group_id` y `min_amount_cents` / `max_amount_cents` (límites inclusivos). Las fechas y horas se interpretan en UTC. Una franja con hora inicial superior a la final cruza la medianoche. Los días seleccionados siguen acotando sus extremos. Los tipos válidos son `DEPOSIT`, `TRANSFER` y `GROUP_SETTLEMENT`.

| Endpoint | Resultado |
| --- | --- |
| `GET /api/admin/transactions` | Movimientos en orden `asc` o `desc` por fecha e ID. `limit` de 1 a 100 (predeterminado 30), `offset` desde 0 y `next_offset` para avanzar. Las páginas son lecturas independientes y una escritura intermedia puede desplazar el offset. |
| `GET /api/admin/insights/timeseries` | Buckets no vacíos ordenados en UTC con `granularity=day\|hour`. Cada bucket incluye conteo, volumen, ticket promedio y desglose de los tres tipos. |
| `GET /api/admin/insights/summary` | Conteo, volumen y desglose filtrados, además de una reconciliación global con el número de cuentas verificadas, ambas sumas y detalle de discrepancias. |

Para promover una cuenta previamente registrada, ejecutar `.venv/bin/python -m backend.manage_admin usuario@ejemplo.com` desde la raíz. El comando respeta `DATABASE_PATH` (entorno o `.env`) y acepta `--database PATH` para indicar otro archivo. Usar `--role USER` para revocar el acceso. Las sesiones activas respetan el nuevo rol en la siguiente solicitud protegida.

#### ADR-010 — Semilla local idempotente

La semilla opera en una transacción de escritura y reutiliza el hash de credenciales, el registro de movimientos y el cálculo de cuotas. Una referencia reservada del ledger identifica la carga confirmada. Una ejecución posterior conserva usuarios, deudas y billeteras, incluso si el grupo ya liquidó el gasto. Una colisión de correo revierte toda la carga. El comando imprime contraseñas aleatorias solo al crear las dos cuentas `USER`. Esto evita distribuir credenciales comunes y requiere guardar esa salida para iniciar sesión más adelante. La promoción a `ADMIN` queda en el comando local de roles. [Semilla](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/seed.py) · [Gestión de roles](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/manage_admin.py)

### 7. Modelo de datos implementado

| Tabla | Datos y restricciones principales |
| --- | --- |
| `users` | ID, correo único normalizado, nombre, hash de contraseña, rol y fecha de registro. |
| `accounts` | ID, usuario único, saldo en centavos, último ID de movimiento aplicado y fecha de actualización. |
| `transactions` | ID, referencia única, cuentas de origen y destino, monto, tipo, nota, grupo opcional y fecha. Los tipos son `DEPOSIT`, `TRANSFER` y `GROUP_SETTLEMENT`. Solo una recarga tiene origen nulo. |
| `shared_groups` | ID, nombre, descripción opcional, creador y fecha. |
| `group_members` | Grupo, usuario y fecha de incorporación. Clave primaria compuesta `(group_id, user_id)`. |
| `group_expenses` | ID, grupo, miembro pagador, descripción, total en centavos y fecha. |
| `expense_splits` | Gasto, grupo, miembro y cuota en centavos. Clave primaria compuesta `(expense_id, user_id)`. |
| `sessions` | Digest del token como clave primaria, usuario y vencimiento como segundos Unix. |

[Esquema inicial](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/schema.sql) · [Migración de sesiones](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/migrations/002_sessions.sql) · [Migración de roles](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/migrations/003_admin.sql)

### 8. Límites y cobertura de integridad

| Qué cubre el código | Límite actual |
| --- | --- |
| Sobregiros, límites de saldo, escrituras concurrentes, rollback tras fallo dentro de una transferencia e inmutabilidad del ledger. [Pruebas de DB](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_db.py) · [Pruebas de billetera](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_wallet.py) | SQLite permite un escritor por archivo. Hay espera acotada y respuesta 503 por contención. No se midió la capacidad bajo carga sostenida ni se probaron cortes abruptos de proceso o de energía. |
| Repetición de recarga, transferencia y liquidación con la misma clave de idempotencia. | La clave es opcional en la API y vive en memoria en el navegador. Tras recargar o volver a iniciar sesión puede perderse y duplicar una operación cuyo resultado quedó incierto. Crear un gasto carece de clave idempotente y un reintento puede duplicar una deuda. |
| Cuotas exactas en el servicio y liquidaciones que vuelven a verificar deuda, crédito y fondos. [Pruebas de grupos](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_groups.py) | Las restricciones SQL validan relaciones y rangos por fila. La suma de cuotas depende del servicio y puede quedar inconsistente si se escribe en la base fuera de ese flujo. |
| La conciliación administrativa detecta descuadres entre ledger y saldos guardados, aun si los descuadres se compensan en el total. [Pruebas de admin](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_admin.py) | La conciliación se ejecuta a petición. No hay alertas automáticas, verificación de obligaciones de grupo, detección de operaciones duplicadas correctamente asentadas, respaldo/restauración automatizados ni flujo de corrección contable. |
| Separación de credenciales, sesiones y permisos de rol. | El perfil del proyecto es local. El código carece de limitación de intentos de inicio de sesión y de rotación automatizada del pepper. Quien tenga acceso de escritura al archivo SQLite puede cambiar datos fuera de la API. |

El esquema STRICT requiere SQLite 3.37 o superior. La prueba de inmutabilidad usa el literal SQL `3000`, compatible con SQLite anterior a 3.46. [Prueba de inmutabilidad](https://github.com/ga-pinto/tikicapital-challenge/blob/main/backend/tests/test_db.py)

### 9. Bitácora de cambios técnicos

- **Inicialización.** Se definieron el monolito local, las garantías ACID, el uso de salt y pepper y la separación entre gastos y liquidaciones.
- **Fase 1.** Se eligieron SQLite WAL, tablas `STRICT`, centavos enteros y un ledger inmutable. Se verificaron inicialización, sobregiros y rollback.
- **Fase 2.** Se agregaron las sesiones en la segunda migración y las claves de idempotencia para recargas y transferencias. Se acotó el cursor del historial al rango de SQLite y se unificó la normalización de correos.
- **Fase 3.** Se implementaron reparto determinista, netos derivados de los registros y liquidaciones vinculadas al grupo. Una prueba comprobó que dos solicitudes simultáneas con claves distintas solo liquidan una vez la misma deuda.
- **Fase 4.** FastAPI pasó a servir el frontend compilado. El cliente conserva la sesión por pestaña y confirma el destino y monto antes de liquidar. La suite reconcilió cuatro billeteras tras 32 transferencias ejecutadas por tandas concurrentes. Se comprobó la demo en Chromium en escritorio y móvil.
- **Mantenimiento documental.** Se cotejaron los ADR con el esquema, la API, la interfaz y las pruebas. Se documentaron el bloqueo efectivo de SQLite, el alcance de las claves idempotentes, el modelo de sesiones y el cálculo de balances de grupo.
- **Fase 4.5.** Se agregó acceso por rol, un comando local de administración y consultas de solo lectura con agrupación temporal y reconciliación por cuenta. Se probó la migración desde la versión 2, los códigos 401 y 403, el cálculo por encima del límite entero seguro de JavaScript y la detección de diferencias que se anulan en el saldo agregado.
- **Fases 4.6 y 4.7.** Se organizaron los documentos bajo `docs/`, se incorporó el escenario local de demo y se ajustaron navegación, historial y presentación de tablas a pantallas más estrechas. Las tablas mantienen sus encabezados y roles accesibles.

---

## Plan de fases

> **Instrucción para Codex:** Revisa este archivo al inicio de cada sesión. Trabaja estrictamente sobre la fase activa, marca con `[x]` cada tarea completada y valida los criterios de aceptación antes de pasar a la siguiente fase.

---

### Estado actual · 7 de diciembre de 2026

| Fase | Estado | Evidencia o pendiente |
| --- | --- | --- |
| 1 · Cimientos | Validada | Esquema, migraciones e integridad financiera con 10 pruebas acumuladas al cierre. |
| 2 · Núcleo P2P | Validada | Registro, autenticación y operaciones de billetera con pruebas de concurrencia y reintentos. |
| 3 · Grupos | Validada | Reparto exacto y liquidación atómica con 24 pruebas acumuladas al cierre. |
| 4 · Entrega | Activa | Aplicación, recorrido de demo e Insights verificados. La tarea 4.3 permanece abierta para la redacción personal del postulante. |

Última verificación técnica registrada: 43 pruebas de backend, semilla comprobada y compilación de TypeScript/Vite correctas. La demo se verificó en Chromium con dos cuentas en escritorio y móvil. La base del reto, Insights, la semilla y los ajustes de documentación e interfaz quedan en `main`. La grabación del video y el envío de la postulación se siguen en la lista de entrega externa.

### Fase 1: Cimientos, Persistencia e Integridad Financiera
**Objetivo:** Configurar la estructura del proyecto, la base de datos local y el motor contable garantizando que no se pierda ni un solo peso.

- [x] **1.1 Estructura del repositorio:** Inicializar carpetas `/backend` (Python) y `/frontend` (JS/TS), configurar entornos virtuales, `.gitignore` y variables de entorno (`.env.example`).
- [x] **1.2 Diseño del esquema de datos:** Definir tablas para `users`, `accounts`, `transactions`, `shared_groups`, `group_members`, `group_expenses` y `expense_splits`.
- [x] **1.3 Motor de integridad financiera:** Implementar centavos enteros, restricciones de saldo en la base de datos y manejo de transacciones ACID.
- [x] **Criterio de aceptación Fase 1:** Esquema creado, migraciones/inicialización funcional en local y pruebas unitarias básicas que impidan saldos negativos o descuadres contables.

---

### Fase 2: Núcleo Transaccional y Autenticación Segura
**Objetivo:** Implementar los 5 requerimientos obligatorios del reto más un sistema de registro/login robusto.

- [x] **2.1 Seguridad y Autenticación:**
  - Registro e inicio de sesión de usuarios.
  - Hashing de contraseñas con Argon2id, salt por hash y HMAC-SHA-256 con pepper del entorno.
  - Emisión de tokens Bearer opacos y revocables para proteger endpoints.
- [x] **2.2 Crear cuenta (Núcleo 01):** Creación automática de billetera/cuenta asociada al usuario con saldo inicial `0`.
- [x] **2.3 Cargar saldo simulado (Núcleo 02):** Endpoint y lógica para recargar saldo a una cuenta registrando el movimiento en el historial.
- [x] **2.4 Transferir saldo P2P (Núcleo 03):** Transferencia atómica entre cuentas del sistema (validando existencia de destino, fondos suficientes, prevención de auto-transferencia y bloqueos contra concurrencia).
- [x] **2.5 Consultar saldo e historial (Núcleo 04 y 05):** Endpoints para obtener saldo actual en tiempo real e historial cronológico detallado de movimientos (entradas, salidas, contexto).
- [x] **Criterio de aceptación Fase 2:** Flujo completo de usuario (registro -> recarga -> transferencia -> consulta) funcionando con pruebas de concurrencia que demuestren cero pérdida/duplicación de dinero.

---

### Fase 3: Módulo Diferencial — Cuentas Compartidas (Estilo Tricount)
**Objetivo:** Construir encima del núcleo una funcionalidad de grupos para dividir gastos y liquidar deudas directamente dentro de la app.

- [x] **3.1 Gestión de grupos (Cuentas compartidas):** Crear un grupo (ej. "Cena cumpleaños", "Roommates") y agregar participantes registrados en el sistema.
- [x] **3.2 Registro y división de gastos:**
  - Permitir que un miembro registre un gasto pagado por él y lo divida entre los participantes (división equitativa o por montos específicos).
  - Manejar correctamente el redondeo de centavos para que la suma de las partes sea exactamente igual al total del gasto.
- [x] **3.3 Cálculo de balances del grupo:** Calcular cuánto debe o le deben a cada participante dentro del grupo en tiempo real.
- [x] **3.4 Liquidación directa (Settlement):** Permitir que un deudor confirme la liquidación desde el grupo y ejecute una transferencia atómica entre billeteras vinculada al grupo en el historial.
- [x] **Criterio de aceptación Fase 3:** Un grupo puede registrar múltiples gastos, calcular balances netos exactos y saldar cuentas moviendo dinero real entre las billeteras del sistema.

---

### Fase 4: Frontend, Pruebas de Estrés y Entregables del Reto
**Objetivo:** Conectar una interfaz clara en JS/TS, blindar el sistema con pruebas y preparar la documentación final.

- [x] **4.1 Frontend en JS/TS:** Interfaz funcional e intuitiva para login/registro, billetera personal (recargar, transferir, historial) y vista de grupos Tricount (crear grupo, añadir gasto, liquidar).
- [x] **4.2 Suite de pruebas de integridad:** Tests automatizados simulando transferencias simultáneas, intentos de sobregiro, fallos a mitad de transacción y redondeos en grupos.
- [ ] **4.3 Documentación final (`README.md`, a cargo del postulante):** Redactar las ocho respuestas en primera persona y con voz propia. La bitácora local contiene insumos técnicos, comandos y resultados de pruebas.
- [x] **4.4 Preparación del Video Demo (< 5 min):** Verificar flujo end-to-end listo para grabar sin script.
- [x] **4.5 Admin & Financial Insights:** Migrar roles, permitir promoción local, proteger las consultas del ledger y exponer la vista administrativa con pruebas de acceso y exactitud.
- [x] **4.6 Documentación y demo reproducible:** Reubicar los documentos de control, documentar el diseño real y sus límites, validar una semilla idempotente y preparar la plantilla de ocho respuestas.
- [x] **4.7 Adaptación del dashboard:** Billetera, navegación y tablas verificadas en Chromium a 1280 y 1366 px, al ancho efectivo de zoom 125% y a 320, 360 y 390 px.
- [x] **4.8 Inicio de sesión compacto:** Ajustar el panel de presentación a la altura de la ventana, validar el formulario sin desplazamiento inicial y servir el favicon.
- [x] **4.9 Historial de billetera:** Actualizar saldo y movimientos sin navegar y permitir consultar el historial completo en una ventana paginada.

---

### Registro de Avances y Notas de Sesión
- Fase 1 validada con 10 pruebas. La inicialización es repetible y SQLite aplica los movimientos al saldo dentro de la misma transacción. Se verificaron sobregiros, inmutabilidad y rollback.
- Fase 2 validada con el flujo de registro, inicio de sesión, recarga, transferencia e historial. Las pruebas concurrentes verificaron conservación de saldo e idempotencia al repetir la misma solicitud. Se verificó que cerrar sesión revoca el token.
- Fase 3 validada con 24 pruebas acumuladas. Se comprobaron reparto con residuo, cuotas personalizadas, permisos, conservación exacta al liquidar y dos intentos simultáneos sobre la misma deuda.
- Fase 4: la compilación TypeScript/Vite y la aplicación servida desde FastAPI pasaron la comprobación en Chromium, con dos usuarios en escritorio y móvil. La suite acumulada verifica 32 transferencias concurrentes por tandas y reconcilia cada billetera con el historial.
- Se cotejaron los documentos de control con la implementación y se actualizó el estado de las fases y la arquitectura.
- La convocatoria se cotejó con el alcance técnico. La autoría del README final queda a cargo del postulante y el registro técnico de Codex se mantiene en `BITACORA_DEV.md`.
- Fase 4.5: roles migrados, promoción local, listado, agrupación temporal y reconciliación administrativa completados. En Chromium se comprobaron el flujo administrativo en escritorio y móvil y la ausencia del menú para una cuenta común.

- Fases 4.6 y 4.7: arquitectura y plan reubicados, semilla y arranque limpio comprobados, y dashboard validado en 21 combinaciones de vista y tamaño con datos de prueba. Se conservó intacta la prueba SQL con el literal `3_000`.

- Compatibilidad: se corrigió el literal SQL de la prueba de inmutabilidad de `3_000` a `3000`. Pasaron las 43 pruebas en el entorno habitual y los tres casos de inmutabilidad en SQLite 3.44.2.

- Fase 4.8: login y registro ajustados al espacio disponible. Chromium confirmó que el formulario de login cabe al ancho efectivo de zoom 125% y en móvil desde 320 × 568 px. El favicon compilado responde HTTP 200. Pasaron las 43 pruebas y la compilación.

- Fase 4.9: Chromium verificó recarga, envío y recepción entre dos cuentas sin cambiar de vista, actualización manual, descarte de una lectura atrasada y 37 movimientos paginados sin duplicados. La ventana se comprobó a 320 px. Pasaron las 43 pruebas y la compilación.

### Entrega externa según la convocatoria

- [x] Publicar la implementación y los documentos de control en la rama `main` del repositorio público de GitHub.
- [ ] Grabar y subir un video de máximo cinco minutos con la demo funcionando y las decisiones explicadas en voz alta.
- [ ] Enviar el correo de postulación con nombre, enlaces al repositorio y al video, CV y enlace al portafolio o GitHub personal.
