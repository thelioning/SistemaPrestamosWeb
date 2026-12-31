# Guía maestra de desarrollo — SistemaPrestamosWeb

> Documento de continuidad y referencia permanente: explica de dónde venimos, dónde estamos, qué falta para terminar y cómo llegaremos a una operación segura en línea.
>
> **Regla principal:** antes de crear una tabla, módulo, función, vista o pantalla nueva, verificar primero si ya existe soporte en la base de datos, backend o frontend. El proyecto ya contiene bastante lógica funcional y no debe duplicarse.

---

## 1. Propósito del proyecto

**SistemaPrestamosWeb** es una aplicación web para administrar un negocio de préstamos informales de tipo **SAN** y **Rédito**.

El objetivo funcional es centralizar:

- clientes;
- préstamos SAN;
- préstamos a Rédito;
- reenganches SAN;
- planes de cuotas;
- pagos;
- abonos a capital;
- pagos mixtos;
- atrasos;
- recibos;
- cierre de caja;
- usuarios y roles;
- reportes;
- historial y auditoría;
- control operativo de cobranza;
- evolución futura hacia una administración completa de cartera y caja.

La aplicación debe poder responder preguntas operativas como:

- ¿Cuánto dinero está prestado?
- ¿Cuánto se ha cobrado?
- ¿Cuánto queda pendiente?
- ¿Qué clientes tienen atraso?
- ¿A quién corresponde cobrar hoy?
- ¿Qué préstamos vencen próximamente?
- ¿Cuál es el historial completo de un cliente?
- ¿Qué usuario realizó o anuló una operación?
- ¿Cuánto efectivo debería existir realmente en caja?

---

## 2. Arquitectura actual

### Backend

- ASP.NET Core Web API
- .NET 10
- Npgsql
- PostgreSQL
- JWT
- QuestPDF

Ubicación:

```text
backend/SistemaPrestamos.Api/
```

### Frontend

- React
- TypeScript
- Vite
- Oxlint

Ubicación:

```text
frontend/
```

### Base de datos

PostgreSQL con esquema principal:

```text
prestamos
```

Base recomendada para desarrollo:

```text
prestamos_san_redito_web_dev
```

La base real de producción/original no debe utilizarse para pruebas de escritura.

### Versionado de base de datos

```text
database/
├── README.md
├── schema/
│   └── 001_schema_inicial.sql
├── migrations/
│   ├── 002_reenganche_san.sql
│   ├── 003_anulacion_pagos.sql
│   ├── 004_cierre_caja.sql
│   └── 005_usuarios_roles.sql
├── seeds/
│   ├── 001_catalogos.sql
│   └── 002_datos_prueba.sql
└── tests/
    ├── README.md
    ├── 001_smoke_schema.sql
    ├── 002_reglas_san.sql
    ├── 003_reglas_redito.sql
    └── 004_anulacion_pagos.sql
```

---

## 3. Estado funcional confirmado

La tabla combina el estado histórico documentado y la revisión de continuidad del 2026-12-31. «Funcional» no equivale a certificado para producción; consultar los criterios de cierre y publicación de las secciones 14 y 18–21.

| Módulo | Base de datos | Backend | Frontend | Estado |
|---|---|---|---|---|
| Autenticación | Sí | Sí | Sí | Completo |
| Roles ADMIN / COBRADOR / CONSULTA | Sí | Sí | Sí | Completo |
| Clientes | Sí | Sí | Sí | Funcional; ficha validada manualmente |
| Préstamos SAN | Sí | Sí | Sí | Funcional |
| Préstamos Rédito | Sí | Sí | Sí | Funcional |
| Reenganche SAN | Sí | Sí | Sí | Funcional |
| Plan de cuotas SAN | Sí | Sí | Sí | Funcional |
| Pagos SAN | Sí | Sí | Sí | Funcional |
| Pago de Rédito | Sí | Sí | Sí | Funcional |
| Abono a capital | Sí | Sí | Sí | Funcional |
| Pago mixto | Sí | Sí | Sí | Funcional |
| Anulación de pagos | Sí | Sí | Sí | Funcional |
| Recibos PDF | Sí | Sí | Sí | Funcional |
| Dashboard | Sí | Sí | Sí | Funcional |
| Atrasos | Sí | Sí | Sí | Funcional |
| Reportes | Sí | Sí | Sí | Funcional |
| Cierre de caja | Sí | Sí | Sí | Parcial |
| Historial del préstamo | Sí | Parcial | Parcial/no centralizado | Parcial |
| Auditoría de usuarios | Sí | Sí | No | Parcial |
| Movimientos de caja | Sí | No integrado claramente | No | Pendiente |
| Cobros del día | Datos disponibles | No | No | Pendiente |
| Próximos vencimientos | Datos disponibles | No | No | Pendiente |
| Expediente completo del cliente | Sí | Sí | Sí | Funcional; validado manualmente el 2026-10-23 |
| Historial crediticio | Datos disponibles | Parcial | No | Pendiente |
| Gastos / egresos | Base parcial | No | No | Pendiente |
| Auditoría global | Parcial | Parcial | No | Pendiente |
| Pruebas automatizadas | 4 scripts SQL | CI de compilación; pruebas de API pendientes | CI de lint/compilación; pruebas funcionales pendientes | Parcial |

---

## 4. Reglas financieras ya verificadas

Las siguientes pruebas se ejecutaron contra la base de desarrollo PostgreSQL y pasaron correctamente:

```text
SMOKE_SCHEMA_OK
REGLAS_SAN_OK
REGLAS_REDITO_OK
ANULACION_SAN_OK
ANULACION_CAPITAL_OK
```

Las pruebas funcionales están diseñadas con:

```sql
BEGIN;
...
ROLLBACK;
```

para evitar que los datos creados durante la prueba queden almacenados.

### SAN

La función de creación debe:

- crear el préstamo;
- calcular `total_a_pagar = cuota * cantidad_periodos`;
- crear el plan de pagos;
- generar las fechas según la frecuencia;
- mantener consistencia entre monto programado, monto pagado y estado de cuota;
- colocar el préstamo en SALDADO cuando todas las cuotas hayan sido pagadas.

### Rédito

Debe distinguir claramente:

- pago de rédito;
- abono a capital;
- pago mixto.

Un pago de rédito no debe reducir el capital pendiente.

Un abono a capital sí debe reducir `capital_pendiente`.

### Anulación

La anulación debe revertir correctamente el efecto financiero del pago y conservar trazabilidad.

La lógica actual exige motivo y registra información de anulación.

---

## 5. Tablas y elementos existentes que deben aprovecharse

Antes de crear nuevas estructuras debe revisarse especialmente lo siguiente.

### `prestamos.cliente`

Actualmente almacena:

```text
id_cliente
nombre
telefono
direccion
documento
estado
fecha_registro
```

Es suficiente como base inicial, pero la experiencia de usuario todavía debe evolucionar hacia una ficha completa del cliente.

### `prestamos.historial_prestamos`

Ya registra eventos importantes, por ejemplo:

```text
PAGO_ANULADO
REENGANCHE_APLICADO
REENGANCHE_CREADO
ORIGEN_REENGANCHE
```

**No crear otra tabla de historial de préstamos sin necesidad.**

El trabajo pendiente es exponer este historial correctamente mediante API y frontend.

### `prestamos.auditoria_usuarios`

Ya existe y el backend registra acciones relacionadas con administración de usuarios.

Trabajo pendiente:

- consulta administrativa;
- interfaz para ADMIN;
- ampliación gradual a otras operaciones críticas.

### `prestamos.movimientos_caja`

Ya existe con estructura para movimientos financieros.

Debe convertirse en el núcleo del futuro módulo de caja completa.

No crear una segunda tabla de movimientos salvo que exista una razón técnica demostrable.

### `prestamos.plan_pagos`

Contiene las fechas de vencimiento necesarias para:

- atrasos;
- cobros de hoy;
- cobros de mañana;
- próximos siete días;
- seguimiento de cuotas parciales.

No hace falta una tabla adicional para calendario de cobros SAN.

---

## 6. Limitaciones actuales identificadas

### 6.1 Clientes

La ficha del cliente está implementada y fue validada manualmente el 2026-10-23. El historial crediticio con indicadores objetivos sigue pendiente. Conservar y verificar la cobertura de la ficha al avanzar:

```text
Datos personales
Préstamos activos
Préstamos saldados
Préstamos atrasados
Pagos
Recibos
Reenganches
Atrasos
Historial
Resumen financiero
```

### 6.2 Cobranza

El sistema identifica atrasos, pero todavía falta una herramienta diaria de cobranza.

Debe existir una vista:

```text
COBROS DE HOY
```

con al menos:

- cliente;
- préstamo;
- número de cuota;
- monto programado;
- monto pagado;
- saldo de la cuota;
- teléfono;
- estado.

Posteriormente:

```text
Hoy
Mañana
Próximos 7 días
Atrasados
```

### 6.3 Historial crediticio

No debe comenzar con un score inventado.

Primero mostrar indicadores objetivos derivados de la información real:

```text
Cantidad total de préstamos
Préstamos saldados
Préstamos activos
Préstamos atrasados
Total histórico prestado
Total histórico pagado
Saldo pendiente
Mayor atraso
Cuotas vencidas actuales
Cantidad de reenganches
```

Cuando estos indicadores estén validados se podrá evaluar una clasificación como Bueno/Regular/Riesgoso.

### 6.4 Caja

El cierre actual sirve principalmente como control de pagos cobrados.

La meta es una caja financiera completa:

```text
Saldo inicial
+ Cobros
+ Otros ingresos
- Desembolsos de préstamos
- Efectivo entregado por reenganches
- Gastos
- Retiros
= Saldo esperado
```

Debe aprovecharse `prestamos.movimientos_caja`.

### 6.5 Auditoría

Existe auditoría de usuarios, pero no una auditoría transversal completa.

Operaciones que deben dejar trazabilidad clara:

```text
CREAR_CLIENTE
EDITAR_CLIENTE
CREAR_PRESTAMO
CAMBIAR_ESTADO_PRESTAMO
REGISTRAR_PAGO
ANULAR_PAGO
CREAR_REENGANCHE
CERRAR_CAJA
REGISTRAR_GASTO
CREAR_USUARIO
CAMBIAR_ROL
DESACTIVAR_USUARIO
```

---

## 7. Hoja de ruta recomendada

### Fase 1 — Aprovechar lo existente

Orden recomendado:

1. Ficha completa del cliente (completada y validada manualmente).
2. Historial del préstamo (siguiente tarea funcional).
3. Historial crediticio del cliente.
4. Cobros del día.
5. Próximos vencimientos.

**Objetivo:** mejorar la operación cotidiana sin alterar todavía la lógica financiera principal.

### Fase 2 — Caja completa

6. Integrar `movimientos_caja` con el backend.
7. Registrar desembolsos de préstamos.
8. Registrar efectivo entregado en reenganches.
9. Registrar gastos.
10. Registrar otros ingresos/egresos.
11. Mejorar cierre de caja.

### Fase 3 — Control y trazabilidad

12. Auditoría global.
13. Más pruebas automáticas.
14. Reportes adicionales.
15. Validaciones de integridad financiera.

### Fase 4 — Preparación y puesta en producción

16. Seguridad, privacidad y permisos por rol.
17. Alojamiento de frontend, API y PostgreSQL; configuración de HTTPS y dominio.
18. Respaldo, restauración, monitoreo y migración de datos bajo autorización.
19. Prueba piloto multiusuario: administrador y socio, con datos ficticios antes de habilitar datos reales.
20. Aceptación y puesta en producción controlada.

### Fase 5 — Expansión opcional posterior

21. PWA / experiencia móvil ampliada.
22. Notificaciones y recordatorios de cobro.
23. Integraciones externas si el negocio realmente las requiere.

---

## 8. Referencia histórica: Ficha del Cliente (completada)

Esta sección conserva el planteamiento original de la ficha del cliente, ya implementada. Se priorizó porque:

- no requiere cambiar las reglas financieras ya validadas;
- reutiliza información existente;
- mejora inmediatamente el uso del sistema;
- servirá como punto de entrada al historial crediticio.

### Objetivo visual

Ejemplo conceptual:

```text
JUAN PÉREZ
Cédula: 000-0000000-0
Teléfono: 809-000-0000
Estado: ACTIVO

Resumen
------------------------------------------------
Préstamos totales        7
Saldados                 5
Activos                  1
Atrasados                1
Total histórico          RD$95,000
Saldo actual             RD$12,500
Mayor atraso             14 días

[Préstamos] [Pagos] [Recibos] [Historial]
```

### Backend requerido

Idealmente debe existir un endpoint de detalle de cliente, por ejemplo:

```text
GET /api/clientes/{id}
```

Puede devolver:

- datos del cliente;
- resumen de cartera;
- préstamos;
- atrasos;
- historial agregado.

No se debe construir una consulta gigantesca sin necesidad. Puede dividirse en endpoints especializados si mejora mantenimiento y rendimiento.

---

## 9. Próximas pruebas requeridas

Agregar gradualmente:

```text
005_reenganche.sql
006_cierre_caja.sql
007_roles_permisos.sql
008_atrasos.sql
009_recibos.sql
010_movimientos_caja.sql
```

Cada prueba financiera debe:

1. preparar únicamente los datos mínimos requeridos;
2. validar resultados con condiciones explícitas;
3. lanzar excepción si algo no coincide;
4. usar `ROLLBACK` cuando sea posible;
5. evitar depender de clientes reales existentes.

---

## 10. Flujo correcto para cambios en base de datos

### Nunca modificar directamente la base de producción como primer paso

Toda evolución de estructura debe seguir este patrón:

```text
1. Analizar necesidad
2. Revisar schema actual
3. Confirmar que la estructura no existe
4. Crear nueva migración SQL
5. Ejecutarla en prestamos_san_redito_web_dev
6. Crear/actualizar prueba SQL
7. Ejecutar pruebas
8. Actualizar backend
9. Actualizar frontend
10. Ejecutar build + lint + pruebas
11. Commit
12. Push
```

### Nomenclatura

Las migraciones deben seguir secuencia:

```text
006_nombre_descriptivo.sql
007_nombre_descriptivo.sql
...
```

No editar una migración ya aplicada para cambiar la historia del proyecto salvo que se esté corrigiendo un error antes de que dicha migración haya sido distribuida/aplicada.

---

## 11. Regeneración del esquema base

El archivo:

```text
database/schema/001_schema_inicial.sql
```

es una fotografía estructural de la base de desarrollo.

Puede regenerarse mediante `pg_dump` solo después de confirmar que la base de desarrollo representa correctamente la estructura deseada.

Ejemplo:

```powershell
pg_dump `
  -U postgres `
  -h localhost `
  --schema-only `
  --no-owner `
  --no-privileges `
  -d prestamos_san_redito_web_dev `
  -f .\database\schema\001_schema_inicial.sql `
  -W
```

No incluir dumps con datos reales en Git.

---

## 12. Seguridad y datos sensibles

No subir al repositorio:

```text
appsettings.Development.json
.env
contraseñas
JWT secrets
connection strings reales
dumps de producción
backups reales
documentos de clientes
cédulas reales
teléfonos reales
recibos PDF reales
logs con información sensible
```

El `.gitignore` debe seguir excluyendo:

```text
.vs/
*.csproj.user
**/bin/
**/obj/
frontend/node_modules/
frontend/dist/
.env
scripts/backups/
scripts/logs/
output/
tmp/
```

---

## 13. Reglas de trabajo para mantener el proyecto limpio

### Antes de programar

- revisar GitHub;
- revisar la base versionada;
- revisar controladores existentes;
- revisar servicios/repositorios existentes;
- revisar la pantalla equivalente más cercana;
- revisar roles y permisos;
- revisar pruebas existentes.

### Al crear un módulo nuevo

Debe conservar:

- estilo visual del resto de la aplicación;
- manejo común de errores;
- autorización del backend;
- restricciones de rol;
- nomenclatura existente;
- consultas parametrizadas;
- transacciones cuando corresponda;
- trazabilidad en operaciones sensibles.

### No aceptar una funcionalidad como terminada solamente porque compila

Debe verificarse:

```text
Build backend
Lint frontend
Build frontend
Prueba de base de datos
Prueba funcional del caso de negocio
Permisos por rol
Estados antes/después
No regresión de módulos relacionados
```

---

## 14. Definition of Done (DoD)

Una funcionalidad se considera terminada cuando cumple todos los puntos aplicables:

- [ ] Requisito funcional claramente definido.
- [ ] Se verificó que no duplicaba funcionalidad existente.
- [ ] Migración versionada si hubo cambio de BD.
- [ ] Consulta/función SQL probada.
- [ ] Backend implementado.
- [ ] Autorización validada.
- [ ] Frontend implementado.
- [ ] Manejo de estados vacío/carga/error.
- [ ] Responsive básico.
- [ ] Prueba automatizada o script reproducible.
- [ ] `dotnet build` exitoso.
- [ ] `npm run lint` exitoso.
- [ ] `npm run build` exitoso.
- [ ] GitHub Actions exitoso.
- [ ] Sin secretos ni datos sensibles.
- [ ] Documentación actualizada.

---

## 15. Comandos frecuentes de validación

### Estado Git

```powershell
git status -sb
```

### Sincronizar

```powershell
git pull origin main
```

### Backend

```powershell
dotnet build .\backend\SistemaPrestamos.Api\SistemaPrestamos.Api.csproj
```

### Frontend

```powershell
Set-Location .\frontend
npm ci
npm run lint
npm run build
Set-Location ..
```

### Smoke test de base de datos

```powershell
psql -U postgres -h localhost -d prestamos_san_redito_web_dev -v ON_ERROR_STOP=1 -f .\database\tests\001_smoke_schema.sql
```

### Reglas SAN

```powershell
psql -U postgres -h localhost -d prestamos_san_redito_web_dev -v ON_ERROR_STOP=1 -f .\database\tests\002_reglas_san.sql
```

### Reglas Rédito

```powershell
psql -U postgres -h localhost -d prestamos_san_redito_web_dev -v ON_ERROR_STOP=1 -f .\database\tests\003_reglas_redito.sql
```

### Anulación

```powershell
psql -U postgres -h localhost -d prestamos_san_redito_web_dev -v ON_ERROR_STOP=1 -f .\database\tests\004_anulacion_pagos.sql
```

---

## 16. Estado de prioridad para la próxima sesión

### Prioridad inmediata

```text
1. Ficha completa del cliente — completada y validada manualmente
2. Historial del préstamo — siguiente tarea funcional, aún pendiente
3. Historial crediticio — pendiente
4. Cobros del día — pendiente
5. Próximos vencimientos — pendiente
```

### Después

```text
6. Movimientos de caja
7. Gastos y egresos
8. Cierre de caja completo
9. Auditoría global
10. Pruebas faltantes y conciliación financiera
11. Seguridad y producción multiusuario — secciones 18–21
```

---

## 17. Regla de continuidad para futuras sesiones o asistentes

Cuando se retome el proyecto:

1. Leer primero este archivo.
2. Revisar `git status -sb`.
3. Revisar el último commit de `main`.
4. No asumir que una tarea pendiente sigue pendiente: comprobar el código actual.
5. No crear tablas ni servicios nuevos antes de buscar equivalentes existentes.
6. No alterar reglas financieras SAN/Rédito sin pruebas que demuestren el cambio.
7. Actualizar este documento cuando cambie de forma significativa el estado del proyecto.

Este archivo es la **única memoria técnica del proyecto y hoja de ruta**; no es documentación del usuario final. Actualizar también el registro de continuidad de la sección 18 al cerrar cada tarea, indicando fecha, evidencia, commit y siguiente paso.


## Actualización 2026-10-23 — Ficha completa del cliente

Estado: **completada y validada funcionalmente**.

La ficha del cliente incluye:
- datos personales;
- total prestado;
- total pagado;
- saldo actual;
- total vencido;
- cantidad de préstamos, activos, saldados y atrasados;
- préstamos;
- pagos;
- recibos PDF;
- historial del cliente;
- estado de cuenta PDF;
- diseño responsive.

### Regla validada para préstamos Rédito

Los conceptos de capital y mora no deben mezclarse.

Para un préstamo Rédito:
- **capital pendiente** = capital que aún no ha sido abonado;
- **réditos pagados** = suma de pagos aplicados de tipo REDITO;
- **réditos vencidos** = réditos exigibles por los períodos ya vencidos menos los réditos pagados;
- **primer período impago** = primer vencimiento periódico que no queda cubierto por los réditos pagados;
- **días de atraso** = días transcurridos desde ese primer período impago;
- **último pago Rédito** se muestra como dato informativo separado y no sustituye la fecha real de inicio de la mora.

Se comprobó manualmente el 2026-10-23 un caso de rédito semanal: se distinguieron el capital pendiente, los períodos impagos, el primer vencimiento descubierto y los días de atraso. Se omiten los datos individuales del cliente y sus importes reales en esta guía versionada. Para regresión, preparar un caso ficticio equivalente, cubriendo además pagos mixtos, parciales, anulados y la regla de cuándo un vencimiento pasa a ser mora. Estas variantes requieren pruebas; no se declaran resueltas.

Esta misma regla debe mantenerse en la ficha, reportes y control global de atrasos.


---

## 18. Registro de continuidad — 2026-12-31

### De dónde venimos

El trabajo anterior estableció la aplicación local ASP.NET Core + React + PostgreSQL; versionó la estructura SQL, las migraciones, catálogos y pruebas; implementó los módulos de préstamos SAN y Rédito, pagos, reenganches, anulaciones, recibos y reportes. Se trabajó la adaptación responsive, recuperación del acceso, cálculo de atrasos y ficha del cliente. El 2026-10-23 se confirmó manualmente la conservación de la pestaña de la ficha en la URL al recargar el navegador.

### Dónde estamos

- Repositorio: `thelioning/SistemaPrestamosWeb`; rama `main`.
- Referencia de código revisada antes de esta actualización documental: `9d33201` — Conserva pestaña de ficha del cliente en la URL.
- PowerShell local confirmado por el propietario el 2026-12-31: árbol limpio y `main` sincronizada con `origin/main` tras `git fetch origin`, en esa referencia.
- [GitHub Actions #43](https://github.com/thelioning/SistemaPrestamosWeb/actions/runs/40011467796): última ejecución de CI del código revisado, exitosa. El workflow compila backend, instala dependencias, ejecuta lint y compila frontend; **no** prueba la API ni ejecuta las pruebas PostgreSQL.
- Las cuatro pruebas SQL versionadas se describen en `database/tests/README.md`. Su éxito previo está registrado en la sección 4; no fueron reejecutadas en esta revisión del 2026-12-31.
- La ficha del cliente ya tiene historial agregado, pagos, préstamos, recibos y navegación persistente. El endpoint de préstamo individual `GET /api/prestamos/{id}` devuelve préstamo y cuotas, pero no historial individual.
- El repositorio está configurado como público al momento de esta revisión. Revisar su visibilidad y el historial Git antes de producción; no subir datos reales ni credenciales.
- La aplicación todavía no tiene un despliegue de producción verificado. El acceso local mediante `localhost` no implica que pueda usarse desde Internet.
- El propietario ha solicitado planificar el acceso en línea de un socio, con operaciones permitidas según su función. La infraestructura, URL definitiva y permisos exactos están pendientes de aprobación.

### Hacia dónde vamos

La primera versión terminada debe permitir manejar préstamos y cobranza, conocer la situación real de cartera y caja, identificar quién hizo cada operación y operar con datos compartidos y protegidos desde computadores y teléfonos. El objetivo es una aplicación interna del negocio, no un portal público para solicitar préstamos ni un producto de Hablemos de Esto.

| ID | Trabajo | Estado | Criterio de aceptación resumido |
|---|---|---|---|
| T01 | Ficha completa del cliente y pestañas | Validación manual previa | Resumen, préstamos, pagos, recibos e historial; recargar conserva pestaña. |
| T02 | Historial individual del préstamo | Siguiente tarea funcional | Reutiliza `prestamos.historial_prestamos`, API protegida y vista con eventos ordenados, comprobados para SAN y Rédito. |
| T03 | Historial crediticio | Pendiente | Indicadores objetivos, sin puntuación de riesgo inventada; conciliados con datos reales de prueba. |
| T04 | Cobros del día | Pendiente | Cuotas y réditos exigibles, pagos parciales y saldo por cobrar; sin confundir vencimiento de hoy y mora. |
| T05 | Próximos vencimientos | Pendiente | Calendario por período/frecuencia, fechas y filtros consistentes. |
| T06 | Caja financiera completa | Pendiente | Desembolsos, efectivo de reenganche, cobros, otros ingresos, gastos, retiros y cierre; sin doble conteo. |
| T07 | Auditoría y permisos | Pendiente | Identidad del usuario, fecha, operación, motivo cuando corresponda; validación de acceso en API. |
| T08 | Pruebas y conciliación | Pendiente | SQL, API, interfaz y casos límite; evitar diferencias entre ficha, atrasos, reportes y caja. |
| T09 | Preparación de producción | Pendiente | Seguridad, configuración, backups restaurables, entorno de pruebas separado, alojamiento y monitoreo. |
| T10 | Piloto con socio y puesta en producción | Pendiente | Cuentas individuales, permisos aprobados, acceso desde dos dispositivos, cambios consistentes, aceptación y plan de reversión. |

No asignar porcentajes de avance sin una medición por requisitos y evidencia. No marcar tareas como completadas por la mera existencia de código.

### Punto exacto para retomar

Una vez aprobada la estrategia de continuidad y acceso en línea, iniciar T02. Revisar `PrestamoRepository.cs`, `PrestamosController.cs`, `PrestamosView.tsx` y los eventos existentes en `prestamos.historial_prestamos`. Reutilizar la consulta de historial agregado como referencia; no duplicar tablas ni modificar las reglas financieras sin necesidad. Incorporar campos de fecha, acción y descripción, orden estable y estados vacío/carga/error. Verificar aislamiento por préstamo, autorización y consistencia con los eventos generados. Registrar las pruebas y el commit al cerrar T02.

## 19. Acceso en línea y relación con Hablemos de Esto

### Arquitectura propuesta (no desplegada ni aprobada definitivamente)

El sitio público `hablemosdeesto.com` y el sistema de préstamos tienen propósitos distintos. El repositorio `thelioning/Hablemos-de-esto-Desarrollo-Web` contiene Next.js y su `README-despliegue.md` prevé Vercel. El sistema de préstamos usa React/Vite, ASP.NET Core .NET 10 y PostgreSQL. No es necesario fusionarlos, reconstruir el frontend ni compartir base de datos o autenticación.

Propuesta: mantener el sitio público y publicar la aplicación interna bajo un subdominio independiente, por ejemplo `prestamos.hablemosdeesto.com`. Esto requiere acceso autorizado a la configuración DNS y HTTPS. El dominio se conserva, y un registro DNS del subdominio puede dirigirlo a otro proveedor. La dirección es ilustrativa: no existe como servicio verificado ni se ha configurado. Si se desea un enlace desde Hablemos de Esto, debe ser una decisión posterior del propietario; no se recomienda promocionar ni exponer información del negocio desde la web de contenidos.

```text
Sitio de divulgación (Next.js)         Sistema privado de préstamos
hablemosdeesto.com                  prestamos.hablemosdeesto.com (propuesto)
         |                                          |
    Sitio público                          HTTPS y autenticación
                                                    |
                                           Frontend React + API .NET
                                                    |
                                           PostgreSQL privado
```

Tanto el administrador como el socio accederán a la misma aplicación y base de datos de producción desde su navegador. No necesitan instalar PostgreSQL, .NET SDK, GitHub ni Visual Studio. La base de datos nunca debe quedar expuesta directamente a Internet. No compartir una contraseña de administrador ni crear copias independientes de los registros en dos equipos.

### Alternativas de alojamiento (evaluar antes de elegir)

| Alternativa | Ventaja | Condiciones y limitaciones |
|---|---|---|
| VPS Linux administrado por el propietario, con Nginx, API .NET 10, frontend compilado y PostgreSQL privado | Control y un único servidor inicial; permite proxy de `/api` bajo el mismo origen. | Requiere administración, parches, copias externas, monitoreo, capacidad y disponibilidad. Un solo servidor es un punto único de fallo. |
| Plataforma administrada compatible con .NET 10 y base PostgreSQL administrada | Menor carga de administración y posibilidad de separar servicios. | Confirmar versiones, límites, persistencia, respaldos, costos comerciales y región; configurar DNS y conexiones privadas. |
| Equipo propio con acceso privado mediante VPN o túnel autenticado | Útil para piloto cerrado sin exponer directamente la red local. | Depende de electricidad, Internet, hardware, mantenimiento y control de acceso. No se propone publicar directamente el equipo Windows ni abrir PostgreSQL al público. |

No contratar alojamiento, cambiar DNS ni instalar servicios sin aprobación. No se han confirmado precios ni proveedor. La alternativa inicial recomendada para evaluar es VPS o plataforma administrada con base privada; un piloto puede emplear acceso privado autenticado. GitHub conserva código, versiones SQL y CI; no reemplaza el servidor de ejecución ni los datos de negocio. Evitar asumir que un plan gratuito permite el uso comercial o proporciona disponibilidad continua.

### Configuración de aplicación a preparar

- Compilar frontend y publicar API para producción; fijar base URL y eliminar dependencias de `localhost`. El frontend usa `VITE_API_URL` y el backend `Frontend:Url`, junto a `ConnectionStrings:Prestamos`, `Jwt:Key`, `Jwt:Issuer` y `Jwt:Audience`; configurar secretos solo en entorno de servidor. Preferir mismo origen HTTPS y proxy de `/api` cuando sea viable; si se separan orígenes, CORS de origen específico. Verificar recarga de rutas de SPA.
- Verificar .NET 10, compatibilidad PostgreSQL, persistencia de recibos/archivos si procede, variables y rutas; no usar datos ficticios en producción. Revisar la configuración de proxy y cabeceras reenviadas.
- `/health` actual confirma respuesta de la API, no la disponibilidad de PostgreSQL. Preparar diagnóstico de disponibilidad sin revelar detalles internos.
- Separar desarrollo, pruebas y producción. Preparar respaldos cifrados con copia externa y restauración probada; definir retención y objetivos de recuperación antes de migrar la base real.
- Configurar HTTPS, firewall, actualización del sistema y dependencias, acceso administrativo restringido, logs sin datos sensibles, monitoreo y verificación posterior al despliegue.

## 20. Cuentas, permisos y protección de información

Los roles existentes son `ADMIN`, `COBRADOR` y `CONSULTA`. La revisión de los controladores confirma restricciones de servidor: crear clientes, préstamos y pagos permite `ADMIN`/`COBRADOR`; anular pagos, reenganchar, actualizar estado del préstamo, gestionar usuarios y cerrar caja requiere `ADMIN`. Las consultas de clientes, préstamos y pagos requieren autenticación. Esto no es una matriz exhaustiva ni certificación de seguridad; comprobar también reportes, recibos, atrasos, acceso directo a endpoints y sesión de usuarios desactivados.

| Usuario | Propuesta de acceso inicial |
|---|---|
| Propietario | `ADMIN`, cuenta individual. |
| Socio solo para ver información | `CONSULTA`, sujeto al alcance real de datos que necesite. |
| Socio que registra cobros | Evaluar `COBRADOR`: actualmente también puede crear clientes y préstamos. Si estas acciones no se autorizan, limitar el permiso antes del piloto. |
| Operaciones especiales | Si se necesitan permisos selectivos (por ejemplo, registrar cobros pero no crear préstamos, o ver caja sin cerrarla), definir una matriz y aplicar autorizaciones específicas en backend y frontend. No asignar `ADMIN` como solución por defecto. |

Pendiente: el propietario debe indicar qué puede consultar o modificar el socio y si hay restricciones por cartera. Validar casos permitidos y denegados con cuentas independientes, incluyendo llamadas directas a la API. Mantener usuario y trazabilidad por cada operación, revocación efectiva, expiración de sesión, protección de inicio de sesión frente a intentos repetidos, manejo de contraseñas y evaluación de autenticación multifactor. Revisar el almacenamiento actual del JWT en `sessionStorage` y su riesgo frente a XSS. Deshabilitar el mecanismo de bootstrap administrativo en producción tras inicializar o mediante un mecanismo controlado; no exponer su clave.

**Condición de privacidad previa a publicar:** el repositorio de código está público. Recomendar convertirlo a privado si corresponde a la política del propietario; no realizar este cambio sin autorización. Auditar código, archivos, ramas, historial y artefactos; retirar material de negocio accidentalmente versionado y rotar secretos expuestos. La edición de una línea en la rama actual no elimina sus versiones históricas. Tener un repositorio privado tampoco sustituye HTTPS, permisos, cifrado y otros controles de producción. No registrar datos personales, claves, estados de cuenta reales o respaldos de producción en Git.

Verificar las obligaciones aplicables de protección de datos y las condiciones operativas del negocio antes de cargar información real en una infraestructura externa. No publicar datos de prueba que representen clientes identificables.

Referencias técnicas revisadas el 2026-12-31:
- [Microsoft Learn — Host and deploy ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy).
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
- [Vercel — Managing DNS records, subdominio hacia servicio externo](https://vercel.com/docs/domains/managing-dns-records).

## 21. Criterios de término de la primera versión y puesta en línea

La publicación es una fase de aceptación, no el equivalente a que el código compile. Completar antes de habilitar operaciones reales:

- [ ] T02–T08 completadas según criterios verificables: cálculos y estados conciliados, caja completa, roles y auditoría.
- [ ] Pruebas SQL reproducibles y pruebas de API/roles, UI responsive, recarga de páginas, pagos simultáneos, anulaciones, reintentos sin duplicar pagos, reenganches, fechas y conciliación; CI ampliado donde corresponda.
- [ ] Alcance, proveedor, presupuesto, región de almacenamiento, dominio y permisos del socio aprobados.
- [ ] Entorno de pruebas separado, configurado con datos ficticios; credenciales de producción independientes.
- [ ] Auditoría de seguridad y privacidad, HTTPS válido, base sin acceso público, manejo de secretos y bloqueo de accesos no autorizados.
- [ ] Backups, restauración comprobada, procedimiento de despliegue y reversión, monitoreo y responsable de operación.
- [ ] Piloto con cuentas individuales y dos dispositivos: consultar el mismo registro, registrar una operación permitida de prueba, verificar que el otro usuario vea el resultado, comprobar denegaciones, cierre de sesión y trazabilidad.
- [ ] Plan y autorización explícita de migración, respaldo antes de ejecutar, conciliación de saldos y registros tras la migración; no copiar ni sobrescribir datos reales sin autorización.
- [ ] Aceptación del propietario y socio, guía corta de operación y actualización de este documento con referencia de versión y URL definitiva.

### Decisiones aún abiertas

1. Dónde alojar la aplicación y PostgreSQL, presupuesto mensual y nivel de administración deseado.
2. Subdominio definitivo o dominio separado; responsable de DNS y certificados.
3. Operaciones y alcance exacto de acceso del socio; confirmar si necesita consultar cartera, recaudar, crear préstamos, ver caja u otras acciones.
4. Fecha, datos y condiciones del piloto; política de respaldo, privacidad y mantenimiento.

### Última anotación de continuidad

| Fecha | Referencia | Trabajo y evidencia | Pendiente inmediato |
|---|---|---|---|
| 2026-10-23 | `9d33201` | Ficha de cliente, navegación persistente confirmada por el propietario; CI #43 exitosa. | Historial del préstamo. |
| 2026-12-31 | Actualización documental sobre `9d33201` | Estado de Git confirmado por el propietario; revisión de la guía, árbol GitHub, CI, controladores y arquitectura del sitio de divulgación. Incorporación de planificación de publicación y acceso del socio; no se cambió código ni BD. | Definir decisiones abiertas de producción y retomar T02 según aprobación del propietario. |
