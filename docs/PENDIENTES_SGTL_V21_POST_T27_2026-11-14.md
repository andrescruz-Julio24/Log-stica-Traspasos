# SGTL v2.1 — Pendientes después de T-18, T-21, T-23, T-24 y T-27

**Corte:** 14 de noviembre de 2026. **Especificación:** `Planteamiento_Sistema_Trazabilidad_Logistica_v2.1_Integrado(2).pdf` (18 páginas, 13-nov-2026). **Rama de desarrollo:** `feat/sgtl-t18-t21-t23-t24-t27-20261113`, PR #6, sobre PR #5 y ramas anteriores. `main` no está integrado.

## Qué está construido y tiene respaldo técnico

- **T-18:** pedido comercial por KG, peso teórico vs real (30→29.4 kg), cajas estimadas, reserva, despacho y referencia de revisión contable sin cálculo monetario.
- **T-21:** programación anticipada vinculada al compromiso del cliente y una reserva real del traspaso; idempotencia e historial.
- **T-23:** perfiles de choferes, disponibilidad, viajes, asignación y sustitución provisional con razón/vigencia, validaciones de solapamiento y auditoría.
- **T-24:** expediente por devolución con discrepancia de pesaje, incidencia, papeleta contable referencial y reintegro independiente y supervisado.
- **T-27:** recepción comercial con aceptación/rechazo parcial en piezas y KG; retorno vinculado y ninguna incorporación automática a stock.
- Otros componentes vigentes por PRs previos: inventario digital oficial en D/PVT/Almacén, catálogo interno, recepciones de proveedor, conteos y ajustes auditados, traspasos bidireccionales, inventario KG/CAJA y pruebas de integración.

**Evidencia de CI del último HEAD de código (`507a4055c7264797c1d7468875cbce2f83f6ad8b`):** [GitHub Actions 43553505485](https://github.com/andrescruz-Julio24/Log-stica-Traspasos/actions/runs/43553505485) **exitoso**. Esto no equivale a UAT ni aprobación de producción. Pruebas específicas: `apps/api/src/modules/escenarios/tests/t18-t21-t23-t24-t27.integration.spec.ts`.

## Brechas pendientes ordenadas por criticidad

| Prioridad | Requisito del PDF | Estado y próxima implementación |
|---|---|---|
| **P0** | LOG-09 / D-07 / T-29 | Roles y permisos persistentes por acción/ubicación/etapa, suplencias y delegaciones autorizadas, motivo/vigencia de ausencia de gerente. Actualmente solo `operator`/`supervisor` generales. Pruebas negativas de autorización. |
| **P0** | LOG-12 / INV-12 / INV-23/24 | Estado multinivel persistente de abastecimiento/preparación/reparto/resultado comercial; verificación completa de cantidad, unidad, reserva exclusiva, ubicación, calidad, incidencias y autorizaciones antes de declarar listo. `refreshOrderState` es parcial. |
| **P0** | LOG-06 / INV-21 / T-20 / T-25 / D-14/17 | Acuse/firma de receptor, bitácora y almacenamiento de archivos de evidencia con integridad, autor, momento, vinculación y permisos; no exigir foto ordinaria. |
| **P1** | LOG-07 / D-06/18 | Gobierno total de devoluciones: autorizadores por caso y área, estado sanitario, devoluciones entre sedes, mercancía cancelada en tránsito, documentos y acuse real de Contabilidad, diferencias/pérdidas y rutas de restitución. |
| **P1** | LOG-05 / T-22/23 / D-05/12 | Turnos y capacidad de chofer, vehículos, disponibilidad real, suplencias normadas, prioridad por fecha/ruta/stock/caducidad, plan de madrugada y trazabilidad de reprogramación. La agenda actual es parcial. |
| **P1** | LOG-04 / D-02/09 | Lote, fecha de caducidad, condición detallada (utilizable/revisión/dañado/bloqueado), FEFO y política de equivalencias CAJA/PIEZA/KG. No inventar conversiones. |
| **P1** | LOG-07 | Flujo completo de incidencias: abierta→asignada→análisis→corrección→verificada→resuelta/reabierta, asignación, severidad, responsables, vencimientos y pruebas. |
| **P1** | LOG-02 / LOG-04 / LOG-12 | Consolidación completa de varios clientes y varios traspasos para KG y piezas, compromiso de cliente común y prevención de asignaciones ficticias; unificación de las dos interfaces de traspasos/reportes sin perder unidad. |
| **P2** | LOG-10 | Alertas persistentes por causa con responsable, fecha límite, confirmación/acciones y deduplicación. La bandeja actual deriva avisos de registros consultados. |
| **P2** | LOG-11 / INV-26 / T-28 | Consulta y exportación anual filtrable, archivo sin truncamiento arbitrario, permisos y recuperación de historial completo (API de auditoría general hoy limita a 200). |
| **P2** | LOG-13 | Métricas por evento y periodo: puntualidad, tiempo por etapa, discrepancia de pesos, devoluciones, prioridades, choferes y reservas. Los reportes actuales son descriptivos. |
| **P2** | LOG-18 / D-08/10/15 | Migración del registro histórico en papel/Excel, prueba de respaldo-restauración, retención, archivos protegidos y resistencia a conectividad inestable. |
| **P2** | LOG-02 / D-13 | Precio comercial según kg real, ajuste monetario, redondeo, autorización y contrato con Contabilidad; no implementar sin fórmula aprobada. |

## Decisiones que deben validarse antes de cerrar la aplicación

- **D-01 decidido posteriormente por el solicitante:** SGTL será el libro oficial digital de los tres inventarios; el papel deja de ser registro oficial una vez migrados y conciliados saldos.
- **D-05, D-07, D-12:** horarios/capacidades, permisos concretos por persona y área, pesos de prioridades y reglas de suplencia.
- **D-06, D-13:** tolerancias y tratamiento comercial de diferencias de peso.
- **D-14, D-17, D-18:** política de firma, evidencia y autorizadores de devoluciones.
- **D-02, D-09, D-10, D-15, D-16:** unidades/lotes, archivo, migración y reconocimiento contable vs operativo del tránsito.
- **Responsable de Almacén:** el PDF integrado dice Erika, mientras notas de versiones previas citan Karen. Confirmar antes de asignar roles nominales.

## Estado y siguiente hito

La cifra **65–70% o 69%** citada anteriormente fue una estimación funcional, no una certificación ponderada; el PR #6 añade alcance real, pero no asignar nueva cifra exacta sin matriz requisito→prueba→UAT.

**Siguiente paso recomendado:** primero autorización granular (P0), verificación estricta de pedido listo y estados multinivel, después evidencias de recepción; luego cerrar devoluciones/rutas/lotes y ejecutar T-01..T-30 con personal responsable.

**Integración:** esta documentación se añade a la rama del PR #6 únicamente. No fusionar PRs apilados, modificar `main` ni operar sobre datos reales sin revisión, validación de migraciones y aprobación formal.
