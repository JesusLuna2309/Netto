# GitHub Copilot Instructions — Proyecto Netto (`netto`)

## 1. Fuente de Verdad y Metodología
- La especificación arquitectónica, modelo de datos, reglas de negocio y criterios de aceptación están definidos en `docs/NETTO_SOFTWARE_DESIGN_SPECIFICATION.md`.
- Sigue estrictamente **Spec-Driven Development (SDD)** y **Test-Driven Development (TDD)**: antes de dar por cerrada cualquier funcionalidad de dominio o datos, implementa y ejecuta su test correspondiente de la matriz `TC-01` a `TC-07`.
- **No sobre-ingenierices ni añadas dependencias de red/backend:** Fase 1 es **100 % Local-First** sobre SQLite (Drift).

## 2. Stack y Estructura Obligatoria
- **Framework:** Flutter 3.x / Dart 3.5+ (`android`, `ios`, `windows`, `macos`).
- **Persistencia:** SQLite con **Drift** (`lib/core/database/`).
- **Estado / DI:** **Riverpod** con anotaciones (`flutter_riverpod`, `riverpod_annotation`).
- **Modelos:** **Freezed** (`freezed_annotation`, `json_annotation`) para entidades inmutables y estados de UI.
- **Arquitectura:** Clean Architecture Feature-First (`lib/core/` + `lib/features/{tenants,dashboard,transactions,budgets_subscriptions,savings_buckets,excel_export}/{domain,data,presentation}`).

## 3. Reglas Críticas de Código (Invariantes Inquebrantables)
1. **Aislamiento Multi-Tenant estricto:**
   - Todas las tablas operativas incluyen `tenant_id` (`TEXT` UUID).
   - Ningún método en DAOs o repositorios puede consultar, insertar, actualizar o borrar datos sin exigir `tenantId` explícito o leer `activeTenantProvider`.
2. **Prohibido `double` para dinero:**
   - Todos los importes monetarios, topes y saldos se almacenan y calculan en **céntimos (`int`)**.
   - El formateo a euros (`#,##0.00 €`, locale `es_ES`) se realiza únicamente en `MoneyUtils` para presentación o al escribir celdas en `SyncfusionExcelExportService`.
3. **Integridad SQLite y Ledger Inmutable:**
   - En `AppDatabase.migration` (`beforeOpen`), ejecutar siempre `await customStatement('PRAGMA foreign_keys = ON;');`.
   - `bucket_ledger` es estrictamente *append-only*: nunca ejecutar `UPDATE` ni `DELETE` físico sobre esta tabla.
   - El resto de tablas usan *soft delete* (`deleted_at` epoch ms nullable); filtrar siempre `deletedAt.isNull()` en consultas activas.
4. **Fechas en Hora Local:**
   - Normalizar fechas de negocio en hora local (`DateTime(year, month, day, hour, minute)`) antes de convertir a epoch ms, evitando desfases UTC en cierres de mes (`YYYY-MM`) o semanas (lunes a domingo).
5. **Exportación Excel sin `#REF!`:**
   - `SyncfusionExcelExportService` debe construir dinámicamente solo las pestañas marcadas en `ExcelExportConfig`. Si una hoja dependiente (ej. `Registro Diario`) no está incluida, inyectar valores calculados en lugar de fórmulas cruzadas entre hojas.

## 4. Flujo de Trabajo y Comandos de Verificación
- Tras crear o modificar tablas Drift, providers `@riverpod` o clases `@freezed`, ejecuta siempre:
  ```bash
  dart run build_runner build --delete-conflicting-outputs
  ```
- Verifica el análisis estático y los tests antes de finalizar cada tarea:
  ```bash
  flutter analyze
  flutter test
  ```
- Mantén el código, nombres de clases, métodos y tests en **inglés técnico limpio**, y los textos visibles de UI, etiquetas de categorías semilla y hojas de Excel en **español de España (`es_ES`)**.