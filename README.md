# Dataset - Caja Arequipa Agencia Laykakota 2025

## Descripción General

Este directorio contiene los datos del proyecto de investigación sobre predicción de morosidad crediticia.

**NOTA IMPORTANTE:** Los datos originales no están incluidos en este repositorio por acuerdos de confidencialidad con la institución financiera. Se proveen únicamente ejemplos anonimizados y estructura de datos.

---

## Estructura del Dataset Original

### `caja_arequipa_laykakota_2025.csv`

- **Registros:** 3,275 clientes
- **Variables predictoras:** 36
- **Variable objetivo:** `morosidad` (0 = No moroso, 1 = Moroso)
- **Periodo:** Enero - Diciembre 2025
- **Fuente:** Caja Arequipa - Agencia Laykakota

### Variables Predictoras por Dimensión

**1. Demográficas y Comerciales (6 variables)**
- edad, genero, estado_civil, nivel_educativo, actividad_economica, ubicacion

**2. Crédito Original (11 variables)**
- monto_aprobado, tasa_interes, plazo_meses, cuota_mensual, tipo_credito,
- garantia, moneda, fecha_desembolso, sucursal_origen, analista, aprobador

**3. Historial Crediticio (7 variables)**
- num_creditos_anteriores, antiguedad_relacion, pagos_puntuales, atrasos_previos,
- calificacion_sbs, tasa_reprogramacion, num_reprogramaciones

**4. Sistema Financiero Externo (3 variables)**
- num_entidades_reportantes, deuda_total_sistema, calificacion_externa_max

**5. Variables Derivadas (9 variables)**
- ratio_cuota_ingreso, capacidad_pago_calculada, tasa_utilizacion,
- estabilidad_laboral_score, ratio_endeudamiento, dias_mora_promedio,
- volatilidad_pagos, tendencia_saldo, indicador_estres_financiero

## Datos Procesados (generados por 02_preprocessing.py)

- `X_train_processed.csv` - Features de entrenamiento (2,620 clientes, 80%)
- `X_test_processed.csv` - Features de prueba (655 clientes, 20%)
- `y_train.csv` - Variable objetivo de entrenamiento
- `y_test.csv` - Variable objetivo de prueba


## Verificación de Integridad

Todos los archivos tienen su hash SHA-256 documentado en:
- `dossier/dossier_sha256.txt`
- `dossier/dossier_visual.png`

## Uso Responsable de los Datos

Los datos se utilizaron exclusivamente para fines académicos de investigación en el marco del Concurso de Póster Científico UNA-Puno 2026.

**Cumplimiento normativo:**
- Ley de Protección de Datos Personales del Perú
- Anonimización completa de identificadores personales
- Autorización institucional para uso académico
