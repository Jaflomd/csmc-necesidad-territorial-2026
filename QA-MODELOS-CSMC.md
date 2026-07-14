# QA - modelos de necesidad CSMC

**Built:** 2026-07-13

## Gate results

- `historical_rows_125`: PASS.
- `planning_units_29`: PASS.
- `historical_keys_unique`: PASS.
- `planning_keys_unique`: PASS.
- `inventory_306`: PASS.
- `strict_active_294`: PASS.
- `dated_296`: PASS.
- `in_process_10`: PASS.
- `planning_supply_active_294`: PASS.
- `planning_supply_dated_296`: PASS.
- `planning_supply_potential_306`: PASS.
- `planning_population_matches_source`: PASS.
- `diris_source_inventory_reconciles`: PASS.

## Oferta 2026

- Inventario total: 306.
- Registros con fecha: 296.
- Estado `ACTIVO`: 294.
- Estado `EN PROCESO`: 10.
- Otros estados no activos: 2.

## Totales estáticos de control

### 2025, 25 regiones

- `model_a`: 587 CSMC equivalentes.
- `model_b_abs_low`: 611 CSMC equivalentes.
- `model_b_abs_central`: 635 CSMC equivalentes.
- `model_b_abs_high`: 685 CSMC equivalentes.
- `model_b_relative_central`: 746 CSMC equivalentes.
- `model_b_band_central`: 636 CSMC equivalentes.

### 2026, 29 unidades de planificación

- `model_a`: 593 CSMC equivalentes.
- `model_b_abs_low`: 618 CSMC equivalentes.
- `model_b_abs_central`: 641 CSMC equivalentes.
- `model_b_abs_high`: 695 CSMC equivalentes.
- `model_b_relative_central`: 747 CSMC equivalentes.
- `model_b_band_central`: 646 CSMC equivalentes.

## Límites

- La densidad de las DIRIS usa un límite inferior conservador: población DIRIS / área completa de la provincia de Lima.
- El modelo absoluto no cambia por esta aproximación porque las cuatro densidades mínimas superan 50 hab./km².
- El modelo relativo 2026 sí depende de esta aproximación y se presenta como sensibilidad exploratoria.
- La capacidad empírica contiene personas atendidas por CSMC fechado, no contactos anuales ni capacidad normativa.
- Los modelos clínico e híbrido permanecen en `PENDING_INPUT` hasta completar parámetros con fuentes.
