# SDD — Netto: Aplicación Multiplataforma Local-First de Control Financiero, Topes, Huchas y Exportación Excel

> **Nombre del Proyecto:** `Netto` (paquete Dart: `netto`)  
> **Descripción Corta:** Netto es una app multiplataforma local-first de finanzas personales diseñada para controlar lo que gastas de verdad. Registra movimientos en segundos, descuenta Bizum y gastos compartidos para calcular tu gasto neto real, fija topes semanales, automatiza huchas de ahorro y exporta informes a Excel.  
> **Versión:** 1.1.0  
> **Fecha:** Diciembre 2026  
> **Enfoque:** Spec-Driven Development (SDD) & Test-Driven Development (TDD)  
> **Stack Principal:** Flutter 3.x (Dart) + SQLite (Drift) + Riverpod + Syncfusion XlsIO + `fl_chart`  
> **Plataformas Objetivo:** Android, iOS, Windows, macOS (`flutter create --project-name netto --org com.netto.app .`)  
> **Arquitectura:** Local-First, Multi-Tenant desde el inicio, Clean Architecture (Feature-First)

---

## 1. Visión General y Guardrails de Ingeniería

### 1.1 Propósito del Sistema
Construir **Netto**, una aplicación nativa multiplataforma de finanzas personales **100 % Local-First**, inspirada en la agilidad de entrada de datos de Monefy ($\le 3$ toques por movimiento), con 5 pilares clave:
1. **Topes estrictos mensuales y semanales** por categoría con semáforo en tiempo real.
2. **Motor de neteo de gastos compartidos (Bizum / Reembolsos)** vinculado al gasto original para que solo compute el coste real neto del usuario.
3. **Auditoría de suscripciones y gastos recurrentes** con simulación de ahorro al marcar suscripciones para cancelar.
4. **Sistema de huchas de ahorro configurables** (*Colchón de Emergencia*, *Fondo Fellowship / Beca*, *Amortización Coche*, etc.) con reglas de aportación fija/porcentual, cascada automática (*overflow*) al completar metas y barrido (*sweep*) de sobrantes de topes a final de mes.
5. **Exportador modular a Excel (`.xlsx`)** con selección dinámica de pestañas, fórmulas nativas recalculables, formatos condicionales y gráficos.

### 1.2 Invariantes y Reglas Obligatorias para Agentes / GitHub Copilot
* **Aislamiento Multi-Tenant estricto:** Toda entidad de negocio debe contener `tenant_id` (`TEXT` UUID). Ninguna consulta o repositorio puede leer ni mutar registros sin filtrar explícitamente por el `tenant_id` activo.
* **Aritmética monetaria entera:** Prohibido usar `double` o `float` para almacenar o calcular importes monetarios. Todo importe se persiste en **céntimos (`int` / `INTEGER`)** (ej. `1492,00 €` $\rightarrow$ `149200`). El formateo a decimal/moneda ocurre exclusivamente en la capa de presentación y en el serializador de exportación.
* **Integridad Referencial en SQLite:** En `AppDatabase.migration` (`beforeOpen`), ejecutar obligatoriamente `await customStatement('PRAGMA foreign_keys = ON;');`.
* **Libro Mayor Inmutable en Huchas (`bucket_ledger`):** Prohibido ejecutar `UPDATE` o `DELETE` físico sobre `bucket_ledger`. Cualquier rectificación se registra mediante un asiento compensatorio.
* **Normalización de Fechas Locales:** Todas las fechas de negocio (`transaction_date`, `entry_date`, `received_date`) se almacenan como epoch milisegundos en hora local normalizada (`DateTime(year, month, day, hour, minute)`) para evitar desplazamientos de día/mes en zonas horarias UTC+1/+2.
* **Generación de Código (`build_runner`):** Siempre que se modifiquen tablas Drift, providers Riverpod anotados o modelos Freezed, ejecutar:
  `dart run build_runner build --delete-conflicting-outputs`
* **Sin dependencias de red en Fase 1:** La aplicación debe arrancar, operar y exportar informes completamente offline.

---

## 2. Stack Tecnológico y Dependencias Exactas (`pubspec.yaml`)

| Capa | Paquete / Herramienta | Rol en la Arquitectura |
| :--- | :--- | :--- |
| **SDK** | Flutter `>=3.24.0` / Dart `>=3.5.0` | Compilación nativa multiplataforma (Android, iOS, Windows, macOS). |
| **Base de datos** | `drift`, `drift_flutter`, `sqlite3_flutter_libs` | ORM/SQL tipado en compilación, migraciones versionadas y `Stream` reactivos. |
| **Estado y DI** | `flutter_riverpod`, `riverpod_annotation` | Gestión de estado reactiva, aislamiento por `activeTenantProvider` e inyección de repositorios. |
| **Inmutabilidad** | `freezed_annotation`, `json_annotation` | Entidades de dominio inmutables, estados de UI y modelos de configuración de exportación. |
| **Codegen (dev)** | `build_runner`, `drift_dev`, `riverpod_generator`, `freezed`, `json_serializable` | Generación determinista de `.g.dart` y `.freezed.dart`. |
| **Gráficos UI** | `fl_chart` | Gráfico de anillo interactivo estilo Monefy en pantalla principal y barras apiladas para huchas. |
| **Exportación Excel** | `syncfusion_flutter_xlsio` | Generación offline de libros `.xlsx` multi-pestaña con fórmulas (`SUMIF`, `IF`, `ROUNDUP`), estilos y gráficos nativos. |
| **Archivos y Compartir** | `path_provider`, `share_plus`, `file_picker` | Guardado local, exportación a hoja de compartir del SO y backup/restore de base de datos. |
| **Seguridad Local** | `local_auth`, `flutter_secure_storage`, `crypto` | Bloqueo biométrico y hash SHA-256 + salt para PIN opcional por tenant. |
| **IDs y Fechas** | `uuid`, `intl` | Generación de UUIDs y formateo regional `es_ES` (`#,##0.00 €`). |
| **Testing** | `flutter_test`, `mocktail`, `drift/native.dart` | Tests unitarios puros de dominio y tests de integración con SQLite en memoria (`NativeDatabase.memory()`). |

> **Nota sobre licencia Syncfusion:** Registrar la clave gratuita *Syncfusion Community License* desde `--dart-define=SYNCFUSION_LICENSE=...` en `main.dart` (si está vacía, continuar sin bloquear ejecución en desarrollo) y mantener `ExcelExportService` tras una interfaz abstracta en `domain`.

---

## 3. Modelo de Datos Relacional (SQLite / Drift)

### 3.1 Diagrama Entidad-Relación (ASCII)

```text
+------------------+       1:N       +--------------------+
|     tenants      |---------------->|     categories     |
+------------------+                 +--------------------+
  |   |   |   |                                |
  |   |   |   | 1:N                            | 1:N
  |   |   |   +--------------------+           v
  |   |   |                        |   +--------------------+
  |   |   | 1:N                    |   |    transactions    |
  |   |   v                        |   +--------------------+
  |   | +--------------------+     |     |               |
  |   | |  recurring_rules   |-----+     | 1:N           | 0..1
  |   | +--------------------+           v               v
  |   |                          +-----------------------------+
  |   | 1:N                      | transaction_reimbursements  |
  |   v                          +-----------------------------+
  | +--------------------+
  | |  savings_buckets   |------+ (self-FK: overflow_target_bucket_id)
  | +--------------------+      |
  |           |                 |
  |           | 1:N             |
  |           v                 |
  | +--------------------+      |
  +>|   bucket_ledger    |<-----+
    +--------------------+
```

### 3.2 Especificación de Tablas e Índices

#### Tabla 1: `tenants`
Espacios de trabajo aislados dentro del dispositivo (ej. *Personal*, *Demo Portfolio*, *Proyecto*).
* `id`: `TEXT` PRIMARY KEY (UUID)
* `name`: `TEXT` NOT NULL
* `currency_code`: `TEXT` NOT NULL DEFAULT `'EUR'`
* `monthly_savings_target_cents`: `INTEGER` NOT NULL DEFAULT `0` (`>= 0` — objetivo de ahorro fijo mensual a repartir entre huchas)
* `pin_hash`: `TEXT` NULLABLE
* `biometric_enabled`: `INTEGER` NOT NULL DEFAULT `0` (bool)
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE

#### Tabla 2: `categories`
Categorías de ingreso y gasto con configuración de topes mensuales y semanales.
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `name`: `TEXT` NOT NULL (ej. `Ocio y Salidas`, `Caprichos y Varios`, `Coche`, `Alimentación`, `Suscripciones`, `Suministros`, `Nómina`)
* `type`: `TEXT` NOT NULL (`'INCOME'` | `'EXPENSE'`)
* `icon_key`: `TEXT` NOT NULL
* `color_hex`: `TEXT` NOT NULL (ej. `'#0F766E'`)
* `monthly_cap_cents`: `INTEGER` NULLABLE (`NULL` si no tiene tope; `> 0` si tiene techo mensual)
* `weekly_cap_enabled`: `INTEGER` NOT NULL DEFAULT `0` (bool: activa cálculo de ritmo semanal `monthly_cap_cents / 4.33`)
* `is_essential`: `INTEGER` NOT NULL DEFAULT `1` (bool)
* `sort_order`: `INTEGER` NOT NULL DEFAULT `0`
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE
* **Índices:** `idx_categories_tenant_type (tenant_id, type, deleted_at)`

#### Tabla 3: `transactions`
Libro mayor de ingresos y gastos brutos.
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `category_id`: `TEXT` NOT NULL REFERENCES `categories(id)`
* `type`: `TEXT` NOT NULL (`'INCOME'` | `'EXPENSE'`)
* `gross_amount_cents`: `INTEGER` NOT NULL (`> 0`)
* `concept`: `TEXT` NOT NULL
* `payment_method`: `TEXT` NOT NULL (`'CARD'` | `'CASH'` | `'BIZUM'` | `'DIRECT_DEBIT'` | `'TRANSFER'`)
* `transaction_date`: `INTEGER` NOT NULL (epoch ms)
* `is_necessary`: `INTEGER` NOT NULL DEFAULT `1` (bool: `1` = Necesario, `0` = Capricho/Prescindible)
* `recurring_rule_id`: `TEXT` NULLABLE REFERENCES `recurring_rules(id)`
* `notes`: `TEXT` NULLABLE
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE
* **Índices:** `idx_tx_tenant_date (tenant_id, transaction_date, deleted_at)`, `idx_tx_tenant_cat (tenant_id, category_id, deleted_at)`

#### Tabla 4: `transaction_reimbursements`
Motor de neteo vinculado (Bizum recibidos / gastos compartidos).
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `parent_expense_id`: `TEXT` NOT NULL REFERENCES `transactions(id)` (debe ser `type == 'EXPENSE'`)
* `linked_income_tx_id`: `TEXT` NULLABLE REFERENCES `transactions(id)` (opcional si el usuario también registró el ingreso en cuenta)
* `payer_name`: `TEXT` NULLABLE (ej. `'Carlos'`, `'Ana'`)
* `amount_cents`: `INTEGER` NOT NULL (`> 0`)
* `status`: `TEXT` NOT NULL (`'PENDING'` | `'RECEIVED'`)
* `received_date`: `INTEGER` NULLABLE
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE
* **Índices:** `idx_reimb_parent (tenant_id, parent_expense_id, deleted_at)`

#### Tabla 5: `recurring_rules`
Plantillas de ingresos fijos, cuotas fijas (ej. letra del coche) y suscripciones auditables.
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `category_id`: `TEXT` NOT NULL REFERENCES `categories(id)`
* `title`: `TEXT` NOT NULL
* `type`: `TEXT` NOT NULL (`'INCOME'` | `'EXPENSE'`)
* `amount_cents`: `INTEGER` NOT NULL (`> 0`)
* `frequency`: `TEXT` NOT NULL (`'MONTHLY'` | `'QUARTERLY'` | `'ANNUAL'`)
* `billing_day`: `INTEGER` NOT NULL (`1..31`)
* `is_subscription`: `INTEGER` NOT NULL DEFAULT `0` (bool)
* `subscription_status`: `TEXT` NOT NULL DEFAULT `'ACTIVE'` (`'ACTIVE'` | `'CANDIDATE_TO_CANCEL'` | `'CANCELLED'`)
* `last_executed_period`: `TEXT` NULLABLE (formato `'YYYY-MM'` para evitar duplicados idempotentes)
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE
* **Índices:** `idx_rec_tenant_sub (tenant_id, is_subscription, deleted_at)`

#### Tabla 6: `savings_buckets`
Huchas de ahorro configurables con reglas de aportación mensual y cascada (*overflow*).
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `name`: `TEXT` NOT NULL (ej. `Colchón Emergencia`, `Fondo Fellowship / Beca`, `Amortización Coche`)
* `target_amount_cents`: `INTEGER` NOT NULL (`> 0`)
* `current_balance_cents`: `INTEGER` NOT NULL DEFAULT `0` (`>= 0`)
* `allocation_mode`: `TEXT` NOT NULL (`'FIXED_AMOUNT'` | `'PERCENTAGE_OF_SAVINGS'`)
* `allocation_value`: `INTEGER` NOT NULL (si `FIXED_AMOUNT`: céntimos; si `PERCENTAGE_OF_SAVINGS`: puntos básicos donde `3500` = `35.00%`)
* `priority_order`: `INTEGER` NOT NULL DEFAULT `0`
* `overflow_target_bucket_id`: `TEXT` NULLABLE REFERENCES `savings_buckets(id)`
* `created_at`: `INTEGER` NOT NULL
* `updated_at`: `INTEGER` NOT NULL
* `deleted_at`: `INTEGER` NULLABLE
* **Índices:** `idx_buckets_tenant_prio (tenant_id, priority_order, deleted_at)`

#### Tabla 7: `bucket_ledger`
Auditoría inmutable (*append-only*) de cada entrada o salida en las huchas.
* `id`: `TEXT` PRIMARY KEY (UUID)
* `tenant_id`: `TEXT` NOT NULL REFERENCES `tenants(id)`
* `bucket_id`: `TEXT` NOT NULL REFERENCES `savings_buckets(id)`
* `amount_cents`: `INTEGER` NOT NULL (positivo = depósito, negativo = retirada/amortización)
* `source`: `TEXT` NOT NULL (`'MONTHLY_AUTO_RULE'` | `'MANUAL_DEPOSIT'` | `'MONTH_END_SWEEP'` | `'OVERFLOW_TRANSFER'` | `'WITHDRAWAL'`)
* `period_key`: `TEXT` NULLABLE (`'YYYY-MM'`)
* `entry_date`: `INTEGER` NOT NULL
* `notes`: `TEXT` NULLABLE
* `created_at`: `INTEGER` NOT NULL
* **Índices:** `idx_ledger_tenant_bucket (tenant_id, bucket_id, entry_date)`

---

## 4. Reglas de Dominio y Algoritmos Exactos

### 4.1 Algoritmo de Neteo de Gastos Compartidos (Bizum)
Dado un gasto $g$ (`type == 'EXPENSE'`):
1. Suma de reembolsos confirmados:
   $$R_{\text{received}}(g) = \sum_{r \in \text{Reimbursements}(g),\, r.\text{status} == \text{'RECEIVED'},\, r.\text{deleted\_at} == \text{null}} r.\text{amount\_cents}$$
2. Suma de reembolsos pendientes de cobro:
   $$R_{\text{pending}}(g) = \sum_{r \in \text{Reimbursements}(g),\, r.\text{status} == \text{'PENDING'},\, r.\text{deleted\_at} == \text{null}} r.\text{amount\_cents}$$
3. **Validación de integridad:** Al crear o editar un reembolso, verificar:
   $$R_{\text{received}}(g) + R_{\text{pending}}(g) + \text{new\_reimbursement} \le g.\text{gross\_amount\_cents}$$
   Si se supera, lanzar excepción de dominio `ReimbursementExceedsGrossExpenseException`.
4. **Coste Neto Computable:**
   $$\text{NetAmount}(g) = g.\text{gross\_amount\_cents} - R_{\text{received}}(g)$$

### 4.2 Cálculo de Semáforo de Topes (Mensual y Semanal)
Para una categoría $c$ y un mes $M$ (`YYYY-MM`):
1. $\text{SpentMonth}(c, M) = \sum_{g \in \text{Expenses}(c, M)} \text{NetAmount}(g)$
2. Si $c.\text{monthly\_cap\_cents} == \text{null}$: estado = `CapStatus.noCap`.
3. Si $c.\text{monthly\_cap\_cents} > 0$:
   * $\text{Ratio} = \frac{\text{SpentMonth}(c, M)}{c.\text{monthly\_cap\_cents}}$
   * Si $\text{Ratio} < 0.80 \implies$ `CapStatus.ok` (Verde)
   * Si $0.80 \le \text{Ratio} \le 1.00 \implies$ `CapStatus.warning` (Ámbar)
   * Si $\text{Ratio} > 1.00 \implies$ `CapStatus.exceeded` (Rojo)
4. **Ritmo Semanal (si `weekly_cap_enabled == true`):**
   * $\text{WeeklyCapCents} = \text{round}\left(\frac{c.\text{monthly\_cap\_cents}}{4.33}\right)$
   * $\text{SpentCurrentWeek}$ = suma de $\text{NetAmount}(g)$ desde el lunes 00:00 de la semana actual hasta domingo 23:59.
   * $\text{WeeklyRemainingCents} = \text{WeeklyCapCents} - \text{SpentCurrentWeek}$.

### 4.3 Ejecución Idempotente de Recurrentes (`ProcessDueRecurringRulesUseCase`)
Se invoca automáticamente al entrar en `HomeDashboardScreen` para el `tenantId` activo y fecha actual `now`:
1. Obtener todas las `recurring_rules` activas del tenant donde `deleted_at == null` y (`is_subscription == false` o `subscription_status != 'CANCELLED'`).
2. Para cada regla cuya `last_executed_period != currentPeriod ('YYYY-MM')` y `billing_day <= now.day` (en frecuencia `MONTHLY`, o mes correspondiente si es `QUARTERLY`/`ANNUAL`):
   * Insertar transacción en `transactions` vinculada mediante `recurring_rule_id` con fecha normalizada `DateTime(now.year, now.month, min(billing_day, daysInMonth))`.
   * Actualizar `last_executed_period = currentPeriod` dentro de la misma transacción ACID.

### 4.4 Cálculo de Suscripciones y Ahorro Potencial
Para cada `recurring_rule` con `is_subscription == true` y `deleted_at == null`:
* **Equivalente Mensual (`monthlyEquivalentCents`):**
  * `'MONTHLY'` $\implies \text{amount\_cents}$
  * `'QUARTERLY'` $\implies \text{round}(\text{amount\_cents} / 3)$
  * `'ANNUAL'` $\implies \text{round}(\text{amount\_cents} / 12)$
* **Métricas agregadas:**
  * `currentMonthlyCostCents`: suma de `monthlyEquivalentCents` donde `subscription_status != 'CANCELLED'`.
  * `projectedMonthlyCostCents`: suma de `monthlyEquivalentCents` donde `subscription_status == 'ACTIVE'`.
  * `potentialMonthlySavingsCents`: `currentMonthlyCostCents - projectedMonthlyCostCents`.
  * `potentialAnnualSavingsCents`: `potentialMonthlySavingsCents * 12`.

### 4.5 Motor de Ahorros Fijos y Cascada de Huchas (`ExecuteMonthlySavingsAllocationUseCase`)
Dado un `tenant_id`, un periodo `YYYY-MM` y el objetivo mensual `plannedSavingsCents` (leído de `tenants.monthly_savings_target_cents` o sobreescrito manualmente en el modal):
1. Verificar idempotencia para el periodo `YYYY-MM` (si ya existen asientos `MONTHLY_AUTO_RULE` para ese `period_key` en el tenant, solicitar confirmación o evitar doble ejecución automática).
2. Ordenar las huchas activas del tenant por `priority_order ASC`.
3. Calcular la asignación base de cada hucha $b$:
   * Si `allocation_mode == 'FIXED_AMOUNT'` $\implies \text{alloc}(b) = b.\text{allocation\_value}$
   * Si `allocation_mode == 'PERCENTAGE_OF_SAVINGS'` $\implies \text{alloc}(b) = \text{round}\left(\frac{\text{plannedSavingsCents} \times b.\text{allocation\_value}}{10000}\right)$
4. Para cada hucha $b$ en orden de prioridad, aplicar depósito con **propagación de overflow** (protegido contra ciclos mediante conjunto `visitedBucketIds`):
   * $\text{Room}(b) = \max(0, b.\text{target\_amount\_cents} - b.\text{current\_balance\_cents})$
   * $\text{DirectDeposit} = \min(\text{alloc}(b), \text{Room}(b))$
   * $\text{Overflow} = \text{alloc}(b) - \text{DirectDeposit}$
   * Si $\text{DirectDeposit} > 0$, registrar en `bucket_ledger` (`source = 'MONTHLY_AUTO_RULE'`, `period_key = period`) y sumar a `b.current_balance_cents`.
   * Mientras $\text{Overflow} > 0$ y $b.\text{overflow\_target\_bucket\_id} \neq \text{null}$ y no visitado:
     * Saltar a la hucha destino $b_{\text{next}}$, calcular su $\text{Room}(b_{\text{next}})$, depositar $\min(\text{Overflow}, \text{Room}(b_{\text{next}}))$ con `source = 'OVERFLOW_TRANSFER'`, y actualizar $\text{Overflow}$.
   * Si tras recorrer toda la cadena aún queda $\text{Overflow} > 0$ (todas las metas llenas), depositar el remanente en la última hucha de la cadena para conservar trazabilidad contable completa.
5. Todo el proceso ocurre dentro de una única transacción ACID de Drift (`database.transaction(...)`).

### 4.6 Cierre de Mes ("Sweep" de Sobrante de Topes)
Al ejecutar `CalculateMonthEndSweepUseCase(tenantId, period)`:
1. Para cada categoría $c$ con `monthly_cap_cents != null`:
   * $\text{Surplus}(c) = \max(0, c.\text{monthly\_cap\_cents} - \text{SpentMonth}(c, \text{period}))$
2. $\text{TotalSweepableCents} = \sum \text{Surplus}(c)$.
3. Si el usuario confirma el volcado hacia una hucha destino (ej. *Amortización Coche*), se inserta un registro en `bucket_ledger` con `source = 'MONTH_END_SWEEP'` y se incrementa `current_balance_cents`.

---

## 5. Especificación del Exportador Configurable a Excel (`.xlsx`)

### 5.1 Contrato de Configuración (`ExcelExportConfig`)
```dart
class ExcelExportConfig {
  final String tenantId;
  final DateTimeRange dateRange;
  final String periodLabel; // ej. "Diciembre 2026"
  final bool includeSummaryDashboard;      // Pestaña 1: Resumen y Topes
  final bool includeBudgetAndCaps;         // Pestaña 2: Presupuesto y Topes Semanales
  final bool includeSubscriptionsAudit;    // Pestaña 3: Suscripciones y Recortes
  final bool includeDetailedTransactions;  // Pestaña 4: Registro Diario + Neteo Bizum
  final bool includeSavingsBucketsPlan;    // Pestaña 5: Huchas y Proyección 24 Meses
}
```

### 5.2 Reglas de Construcción Dinámica en `ExcelExportService`
1. **Validación previa:** Al menos una bandera `include*` debe ser `true` (si todas son `false`, lanzar `EmptyExportSelectionException`).
2. **Integridad de fórmulas entre pestañas:**
   * Si `includeSummaryDashboard == true` y `includeDetailedTransactions == true`, las celdas de gasto real en *Resumen* usan fórmulas dinámicas `=SUMIF('Registro Diario'!D5:D500, "Ocio y Salidas", 'Registro Diario'!G5:G500)` apuntando a la columna de **Importe Neto Real**.
   * Si `includeSummaryDashboard == true` pero el usuario **desmarcó** `includeDetailedTransactions`, el builder inyecta directamente el valor numérico calculado en Dart en lugar de una fórmula `SUMIF` hacia una hoja inexistente, garantizando **cero errores `#REF!`** en Excel/LibreOffice.
3. **Estructura de columnas de la pestaña `Registro Diario` (cuando se incluye):**
   * `Col B`: Fecha (`YYYY-MM-DD`)
   * `Col C`: Concepto
   * `Col D`: Categoría
   * `Col E`: Importe Bruto (`#,##0.00 €`)
   * `Col F`: Bizum / Reembolsos Recibidos (`#,##0.00 €`)
   * `Col G`: **Importe Neto Real** (`=E{row}-F{row}`, `#,##0.00 €`)
   * `Col H`: Pendiente de Cobrar (`#,##0.00 €`)
   * `Col I`: Necesario vs Capricho
   * `Col J`: Método de Pago
4. **Nombre de archivo de salida:** `Netto_Informe_{TenantName}_{YYYY_MM}.xlsx` (sanitizado sin caracteres especiales).

---

## 6. Arquitectura de Software y Estructura de Carpetas del Proyecto

```text
netto/
├── .github/
│   └── copilot-instructions.md          # Reglas cortas de contexto para Copilot
├── docs/
│   └── SDD_NETTO.md                     # Este documento de especificación (fuente de verdad)
├── pubspec.yaml
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/
│   │   ├── database/
│   │   │   ├── app_database.dart              # DriftDatabase + PRAGMA foreign_keys + seed
│   │   │   ├── tables/
│   │   │   │   ├── tenants_table.dart
│   │   │   │   ├── categories_table.dart
│   │   │   │   ├── transactions_table.dart
│   │   │   │   ├── transaction_reimbursements_table.dart
│   │   │   │   ├── recurring_rules_table.dart
│   │   │   │   ├── savings_buckets_table.dart
│   │   │   │   └── bucket_ledger_table.dart
│   │   │   └── daos/
│   │   │       ├── tenants_dao.dart
│   │   │       ├── transactions_dao.dart
│   │   │       ├── budgets_dao.dart
│   │   │       └── buckets_dao.dart
│   │   ├── errors/
│   │   │   └── domain_exceptions.dart
│   │   ├── security/
│   │   │   ├── active_tenant_provider.dart
│   │   │   └── local_auth_service.dart
│   │   └── utils/
│   │       ├── money_utils.dart               # Conversión céntimos <-> EUR y formateo
│   │       └── date_period_utils.dart         # Cálculo de mes, semana lunes-domingo y 4.33
│   └── features/
│       ├── tenants/
│       │   ├── domain/
│       │   ├── data/
│       │   └── presentation/
│       │       └── tenant_gate_screen.dart
│       ├── dashboard/
│       │   └── presentation/
│       │       ├── home_dashboard_screen.dart # Gráfico anillo estilo Monefy + Semáforo topes
│       │       └── widgets/
│       │           ├── expense_ring_chart.dart
│       │           └── cap_traffic_light_card.dart
│       ├── transactions/
│       │   ├── domain/
│       │   │   ├── entities/
│       │   │   └── usecases/
│       │   │       ├── create_transaction_usecase.dart
│       │   │       └── add_reimbursement_usecase.dart
│       │   └── presentation/
│       │       ├── quick_transaction_sheet.dart
│       │       └── transaction_detail_screen.dart
│       ├── budgets_subscriptions/
│       │   ├── domain/
│       │   │   └── usecases/
│       │   │       ├── calculate_category_cap_status_usecase.dart
│       │   │       ├── calculate_subscription_savings_usecase.dart
│       │   │       └── process_due_recurring_rules_usecase.dart
│       │   └── presentation/
│       │       └── budget_and_subscriptions_screen.dart
│       ├── savings_buckets/
│       │   ├── domain/
│       │   │   └── usecases/
│       │   │       ├── execute_monthly_savings_allocation_usecase.dart
│       │   │       └── calculate_month_end_sweep_usecase.dart
│       │   └── presentation/
│       │       └── savings_buckets_screen.dart
│       └── excel_export/
│           ├── domain/
│           │   ├── excel_export_config.dart
│           │   └── excel_export_service.dart
│           ├── data/
│           │   └── syncfusion_excel_export_service.dart
│           └── presentation/
│               └── export_config_dialog.dart
└── test/
    ├── unit/
    │   ├── net_expense_reimbursement_test.dart
    │   ├── cap_traffic_light_test.dart
    │   ├── subscription_savings_test.dart
    │   └── buckets_cascade_allocation_test.dart
    └── integration/
        ├── tenant_isolation_dao_test.dart
        └── excel_export_service_test.dart
```

---

## 7. Datos Semilla (*Seed*) al Crear un Nuevo Tenant

Cuando el usuario crea un nuevo perfil/tenant con plantilla **"Plan Control Total"**, se insertan automáticamente dentro de una transacción:
1. **Configuración base del Tenant:**
   * `monthly_savings_target_cents = 63000` (`630,00 €/mes`)
2. **Categorías iniciales:**
   * `Coche` (`EXPENSE`, sin tope variable, esencial)
   * `Suscripciones` (`EXPENSE`, esencial/recortable)
   * `Suministros` (`EXPENSE`, esencial)
   * `Alimentación` (`EXPENSE`, tope mensual `210,00 €` -> `21000`, `weekly_cap_enabled = true`, esencial)
   * `Ocio y Salidas` (`EXPENSE`, tope mensual `100,00 €` -> `10000`, `weekly_cap_enabled = true`, no esencial)
   * `Caprichos y Varios` (`EXPENSE`, tope mensual `45,00 €` -> `4500`, `weekly_cap_enabled = true`, no esencial)
   * `Gasolina y Otros` (`EXPENSE`, tope mensual `110,00 €` -> `11000`, esencial)
   * `Nómina / Ingresos` (`INCOME`)
3. **Huchas iniciales preconfiguradas en cascada:**
   * Hucha 1 (`priority_order = 1`): `Colchón Emergencia` — Meta `2.500,00 €` (`250000`), Asignación `35 %` (`3500` bps), Overflow $\rightarrow$ `Hucha 3`.
   * Hucha 2 (`priority_order = 2`): `Fondo Fellowship / Beca` — Meta `3.000,00 €` (`300000`), Asignación `35 %` (`3500` bps), Overflow $\rightarrow$ `Hucha 3`.
   * Hucha 3 (`priority_order = 3`): `Amortización Coche` — Meta `4.000,00 €` (`400000`), Asignación `30 %` (`3000` bps), Overflow $\rightarrow$ `null`.

---

## 8. Matriz de Pruebas y Criterios de Aceptación (TDD / BDD)

Todo Pull Request o generación de código asistida por GitHub Copilot debe superar estos casos de prueba automatizados:

| ID | Escenario (Given / When / Then) | Capa de Test |
| :--- | :--- | :--- |
| **TC-01** | **Aislamiento Multi-Tenant:** Dado `Tenant A` con 3 gastos y `Tenant B` vacío, al consultar transacciones, topes o huchas con `tenantId = B`, todos los totales devuelven `0` y listas vacías. | Integration (`NativeDatabase.memory()`) |
| **TC-02** | **Neteo de Bizum parcial y total:** Dado un gasto de `6000` céntimos (`60,00 €`) en *Ocio y Salidas* (tope `10000` céntimos), al añadir dos reembolsos `RECEIVED` de `2000` céntimos cada uno y uno `PENDING` de `1000` céntimos, `NetAmount` es `2000` céntimos (`20,00 €`), el porcentaje de tope es `20.0%` (`CapStatus.ok`) y el pendiente es `1000` céntimos. | Unit + Integration |
| **TC-03** | **Bloqueo de sobre-reembolso:** Dado un gasto bruto de `5000` céntimos con un reembolso previo de `3000` céntimos, intentar registrar otro reembolso de `2500` céntimos lanza `ReimbursementExceedsGrossExpenseException`. | Unit |
| **TC-04** | **Umbrales de Semáforo de Tope:** Con tope `10000` céntimos: gasto neto `7999` $\rightarrow$ `CapStatus.ok`; gasto neto `8000` $\rightarrow$ `CapStatus.warning`; gasto neto `10001` $\rightarrow$ `CapStatus.exceeded`. | Unit |
| **TC-05** | **Auditoría de Suscripciones:** Dada una suscripción anual de `4990` céntimos (`ACTIVE`) y una mensual de `2000` céntimos (`CANDIDATE_TO_CANCEL`), el coste mensual actual es `2416` céntimos (`416 + 2000`), el proyectado es `416` céntimos y el ahorro anual potencial es `24000` céntimos (`240,00 €`). | Unit |
| **TC-06** | **Cascada de Huchas (*Overflow*):** Dada Hucha 1 (`saldo: 240000`, `meta: 250000`, `overflow -> Hucha 3`) y aporte mensual de `22000` céntimos, tras ejecutar el reparto mensual Hucha 1 queda en `250000` (`100%`) y Hucha 3 recibe los `12000` céntimos sobrantes con `source = 'OVERFLOW_TRANSFER'`. | Integration (ACID Tx) |
| **TC-07** | **Exportación Excel Modular sin `#REF!`:** Al generar un `.xlsx` con `includeSummaryDashboard = true` y `includeDetailedTransactions = false`, el archivo contiene únicamente la hoja `Resumen y Topes`, es legible por librería de inspección y ninguna celda contiene `#REF!`, `#NAME?` o `#VALUE!`. | Integration |

---

## 9. Orden de Ejecución Recomendado para GitHub Copilot

1. **Prompt 1 (Scaffolding & DB):** *"Lee `docs/SDD_NETTO.md`. Configura `pubspec.yaml`, crea las 7 tablas Drift en `lib/core/database/tables/`, `app_database.dart` con `PRAGMA foreign_keys = ON`, los DAOs con filtro estricto por `tenant_id` y el seed de la Sección 7. Ejecuta `build_runner`."*
2. **Prompt 2 (Domain & TDD):** *"Implementa los casos de uso de la Sección 4 usando aritmética entera en céntimos y escribe la suite completa de tests `TC-01` a `TC-06` de la Sección 8."*
3. **Prompt 3 (Excel Export):** *"Implementa `SyncfusionExcelExportService` siguiendo la Sección 5 y valida con el test `TC-07` que desactivar pestañas no rompe ninguna fórmula."*
4. **Prompt 4 (UI Local-First):** *"Construye las pantallas en `lib/features/*/presentation` conectadas vía Riverpod: `TenantGateScreen`, `HomeDashboardScreen` con `fl_chart`, `QuickTransactionSheet` con vinculación de Bizum, `BudgetAndSubscriptionsScreen` y `SavingsBucketsScreen`."*