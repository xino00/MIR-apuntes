---
tags: [auditoria, mantenimiento, urgencias, guardias]
fecha: 2026-12-20
estado: pendiente de revisión
ambito: 11 MUST + 50_Guardias/02 + 50_Guardias/03
description: Auditoría clínica offline de consistencia entre MUST, Policlínicas (02), Boxes (03), 10_Patologias/, PROA FJD y 20_farmacos/.
---


# 01 — Consistencia Clínica: MUST y Guardias (`02` y `03`)

> [!info] Alcance y reglas aplicadas
> - **Archivos auditados (13):** los 11 archivos de `30_Urgencias/MUST/`, `50_Guardias/02 - Plantilla Policlínicas Urgencias.md` (1.715 líneas) y `50_Guardias/03 - Protocolos Rápidos Boxes Urgencias.md` (1.402 líneas).
> - **Fuera de alcance por acuerdo:** `01`/`01b` (Curas), COT (`05`, `05a`, `05b`, `07`, `08`) y Pediatría (`06`, `06a`).
> - **Auditoría 100 % offline/local:** cero consultas web. Si la nota comparada **NO** tiene `last_fact_checked` (ni es autoridad `PROA FJD`), **no se asume quién gana** y se etiqueta como `requiere cotejo con Libros y referencias/ o CIMA (Fase 2)`.
> - **Sin duplicar `FACT_CHECK_2026-07-13/`:** no se repiten sus 43 hallazgos ya redactados (`ITU-01..11`, `ITS-01..19`, `COVID-01..08`, `NAC-01..05`), que entran como bloque `P0` en [[00_Inbox/AUDITORIA_VAULT_2026-12-20/00_INDEX|Índice Auditoría 2026-12-20]].
> - **Estado de `claritromicina 500 mg/15 h` en `03`:** **ya corregido** a `500mg/12h` en líneas 153 y 156 (solo queda errata formal `Ceftarolina 600mg12h` y falta de `)` de cierre en L156).
> - **Marcadores de conflicto Git:** `0` encontrados tanto en `02` como en `03`.

## Resumen cuantitativo

| Archivo | 🔴 Crítico | 🟠 Alto | 🟢 Moderado | ⚪ Menor | Total |
|---|---:|---:|---:|---:|---:|
| `50_Guardias/03 - Protocolos Rápidos Boxes Urgencias.md` | 9 | 13 | 16 | 1 | 39 |
| `50_Guardias/02 - Plantilla Policlínicas Urgencias.md` | 6 | 14 | 9 | 4 | 33 |
| `MUST - Agitación Psicomotriz.md` | 1 | 1 | 1 | 1 | 4 |
| `MUST - Cefalea.md` | 1 | 4 | 3 | 1 | 9 |
| `MUST - Disnea.md` | 2 | 1 | 3 | 1 | 7 |
| `MUST - Dolor Abdominal.md` | 2 | 2 | 1 | 1 | 6 |
| `MUST - Dolor Torácico.md` | 0 | 1 | 2 | 1 | 4 |
| `MUST - Déficit Neurológico.md` | 0 | 4 | 1 | 1 | 6 |
| `MUST - Fiebre sin Foco.md` | 1 | 7 | 7 | 3 | 18 |
| `MUST - Mareo y Vértigo.md` | 0 | 0 | 2 | 1 | 3 |
| `MUST - Sepsis.md` | 1 | 4 | 3 | 1 | 9 |
| `MUST - Síncope.md` | 0 | 2 | 4 | 4 | 10 |
| `MUST - Síndrome Confusional Agudo.md` | 0 | 2 | 3 | 2 | 7 |
| **TOTAL `CONS`** | **23** | **55** | **55** | **22** | **155** |

*(Nota: los 22 ítems `⚪ Menor` incluyen bloques consolidados de erratas tipográficas de `03` y `02`.)*

---

## Parte A — `50_Guardias/03 - Protocolos Rápidos Boxes Urgencias.md`

### 🔴 Críticos (`CONS-B01` a `CONS-B09`)

- **CONS-B01 · EPOC — `Actocortina 0.5mg/kg IV` (infradosis 4× de corticoide)**
  - **Ubicación:** `03` L106 (`NEUMOLOGÍA > EXACERBACIÓN DE EPOC > TRATAMIENTO`).
  - **Texto literal:** `Actocortina 0.5mg/kg IV primeros 3 días, luego VO.`
  - **Referencia:** `20_farmacos/Hidrocortisona.md` L8 (*sin `last_fact_checked`*) (`20 mg = 5 mg Prednisona = 4 mg Metilprednisolona`); `10_Patologias/04_Neumologia/EPOC - Exacerbación y Manejo Agudo.md` L52 (`last_fact_checked: 2026-05-19`: `Prednisona 40 mg VO/d × 5 días`).
  - **Dictamen:** Error crítico de fármaco/dosis (probable confusión con metilprednisolona; 0,5 mg/kg de hidrocortisona en 70 kg = 35 mg ≈ 8,75 mg de prednisona). Requiere cotejo CIMA (Fase 2) para pauta alternativa exacta de hidrocortisona.
  - **Propuesta:** `Metilprednisolona 0,5 mg/kg/d IV (o 40 mg/d IV si intolerancia oral)` o hidrocortisona a dosis equivalente tras cotejo Fase 2.

- **CONS-B02 · EII — `Vitamina D 400-800 mg/d` (error de unidad ×1.000, propagado a `Colitis Ulcerosa.md`)**
  - **Ubicación:** `03` L657 y L748.
  - **Texto literal:** L657: `En pacientes de riesgo añadir Omeprazol 20mg/d + Calcio 1.000-1200/d + Vitamina D 400-800mg/d.` · L748: `4. Calcio (1000-1200 mg/día) y vitamina D (400-800 mg/día)`.
  - **Referencia:** `10_Patologias/05_Digestivo/Colitis Ulcerosa.md` (`last_fact_checked: 2026-04-21`) **heredó el mismo error** en L67, L111, L173 y L221. Sin ficha de vitamina D en `20_farmacos/`.
  - **Dictamen:** Error crítico de unidad (`mg/d` en lugar de **`UI/d`**; ×1.000). Propagar corrección a `Colitis Ulcerosa.md`.
  - **Propuesta:** `Calcio 1.000–1.200 mg/día + Vitamina D 400–800 UI/día` (cotejar unidad estándar con CIMA en Fase 2 si procede).

- **CONS-B03 · SIADH — `Urea 30mg/d o 15mg/12h` (error de unidad ×1.000)**
  - **Ubicación:** `03` L1170.
  - **Texto literal:** `Si mala respuesta a restricción hídrica: Urea 30mg/d o 15mg/12h. Pero sabe horrible. Mejor en neurocríticos y sonda nasogástrica.`
  - **Referencia:** Contradicción interna con `03` L1140 (`Urea oral 0.25-0.5 g/kg/d`). `30_Urgencias/Ionico_AcidoBase/Hiponatremia.md` (*sin `last_fact_checked`*) no detalla dosis.
  - **Dictamen:** Error de unidad ×1.000 (`mg` por **`g`**). Requiere cotejo con guía europea/CIMA (Fase 2).
  - **Propuesta:** `Urea 30 g/día (o 15 g/12 h)`.

- **CONS-B04 · PBE — Desigualdad invertida `Cr menor 1mg7dl` y omisión del nombre `Albúmina` (propagado a `Complicaciones de la Cirrosis Hepática.md`)**
  - **Ubicación:** `03` L932.
  - **Texto literal:** `Profilaxis síndrome hepato-renal: 1.5g/kg/24h IV y 1g/kg/24h el 3er día en pacientes con Br mayor 4, Cr menor 1mg7dl o BUN mayor 30.`
  - **Referencia:** `10_Patologias/05_Digestivo/Complicaciones de la Cirrosis Hepática.md` (`last_fact_checked: 2026-04-21`) **heredó el mismo bug `Cr <1 mg/dl`** en L78 y L148.
  - **Dictamen:** Triple error crítico: omite `Albúmina`, invierte el signo (`Cr < 1` en vez de **`Cr > 1 mg/dL`**), typo `mg7dl` y `/24h` confuso. Requiere cotejo con EASL/Manual 12 Oct (Fase 2) y propagación a `Complicaciones de la Cirrosis Hepática.md`.
  - **Propuesta:** `Profilaxis SHR: Albúmina IV 1,5 g/kg el día 1 y 1 g/kg el día 3 si Br >4 mg/dL, Cr >1 mg/dL o BUN >30 mg/dL.`

- **CONS-B05 · PBS (Runyon) — Desigualdad invertida `Proteínas < 1gr/dl`**
  - **Ubicación:** `03` L939–L941.
  - **Texto literal:** `Líquido ascítico: >2:` / `Glucosa < 50mg/dl` / `Proteínas < 1gr/dl`.
  - **Referencia:** Contradicción interna con `03` L906 (`Proteínas mayores de 1g/dl`) y `Complicaciones de la Cirrosis Hepática.md` L44 y L54 (`last_fact_checked: 2026-04-21`: PBE `<1 g/dl`, PBS `>1 g/dl`).
  - **Dictamen:** Error crítico (es criterio de PBE, no de PBS).
  - **Propuesta:** `Líquido ascítico (≥2 criterios de Runyon): Glucosa <50 mg/dL · Proteínas >1 g/dL · LDH >LSN sérico.`

- **CONS-B06 · Ingreso — `Necesidades diarias de glucosa: 100-150mg` (error de unidad ×1.000)**
  - **Ubicación:** `03` L53.
  - **Texto literal:** `Necesidades diarias de glucosa: 100-150mg`.
  - **Dictamen:** Error de unidad ×1.000 (`mg` en lugar de **`g/día`**). Requiere cotejo Fase 2 si se desea fuente literal.
  - **Propuesta:** `Necesidades diarias de glucosa: 100–150 g/día.`

- **CONS-B07 · Hiperglucemia Simple — `inicio mediación hipoglucemiante` (sentido clínico invertido)**
  - **Ubicación:** `03` L1252.
  - **Texto literal:** `Factores desencadenantes: inicio mediación hipoglucemiante (CTC, diuréticos, cocaína…), omisión u abandono de tto hipoglucemiante...`
  - **Referencia:** `Cetoacidosis Diabética (CAD).md` L67 y `Síndrome Hiperglucémico Hiperosmolar (SHH).md` L62 (`last_fact_checked: 2026-06-09`).
  - **Dictamen:** Error conceptual/typo crítico (los CTC, diuréticos y cocaína son **hiperglucemiantes**).
  - **Propuesta:** `inicio de medicación hiperglucemiante (CTC, diuréticos, cocaína…)`.

- **CONS-B08 · Hiperpotasemia — Fórmula errónea `NaCO3` y contradicción interna con `Resincalcio`**
  - **Ubicación:** `03` L1233, L1234, L1236 y L1238.
  - **Texto literal:** L1233 `250-500ml NaCO3 1/6M` · L1234 `EVITAR resinas clásicas (poliestireno sulfonato / Resincalcio)` · L1236 `Resincalcio ... NaCO3` · L1238 `Resinas de intercambio`.
  - **Referencia:** `30_Urgencias/Ionico_AcidoBase/Hiperpotasemia.md` L66, L74–L76 (*sin `last_fact_checked`*).
  - **Dictamen:** `NaCO₃` es carbonato sódico (cáustico), no bicarbonato (**`NaHCO₃`**); además se contradice en el uso de resinas clásicas entre grave vs moderada/leve. Requiere cotejo Fase 2.
  - **Propuesta:** Cambiar `NaCO3` → `NaHCO₃` y sustituir `Resincalcio`/resinas clásicas en moderada y leve por `SZC o patiromer`.

- **CONS-B09 · Código Sepsis — Ambigüedad `Ceftazidima/Piper-Tazo + Amika/Meropenem` (doble betalactámico)**
  - **Ubicación:** `03` L1401.
  - **Texto literal:** `| URINARIA | Ceftazidima/Piper-Tazo + Amika/Meropenem Si MR: Meropenem + Amika Si SARM o Enterococo: + Vanco | Aztreonam + Amikacina |`
  - **Referencia:** `Sepsis - Antiinfecciosos y Soporte Vital.md` (*sin `last_fact_checked`*). Nota: no duplica `ITU-02` (gentamicina aislada).
  - **Dictamen:** Permite interpretar doble betalactámico (`Ceftazidima o Pip-Tazo + Meropenem`). Requiere cotejo con `PROA FJD` vigente (Fase 2).
  - **Propuesta:** Reescribir inequívocamente: `(Ceftazidima o Piper-Tazo) + Amikacina · Si riesgo MR/BLEE: Meropenem ± Amikacina`.

### 🟠 Altos (`CONS-B10` a `CONS-B22`)

| ID | Línea(s) | Tema | Discrepancia resumida | Jerarquía / Acción |
|---|---|---|---|---|
| `CONS-B10` | L154, L157 | NAC — `Levofloxacino 500mg/12h` | Doble de la dosis ambulatoria `500 mg/24 h` | `PROA - Infecciones Respiratorias.md` L53/L55 → L154 a `500 mg/24 h`; L157 cotejo CIMA Fase 2 (`750 mg/24 h` vs `500 mg/12 h`) |
| `CONS-B11` | L211–L212 | Crisis Asmática — `Formoterol/Budesonida (6/160)` y `Foster (6/200)` | Posible error de concentración/indicación MART (copiado a `Broncoespasmo en IRVA.md` L37–38) | *Sin `last_fact_checked`* → cotejo CIMA Fase 2 (Symbicort `160/4,5`; Foster MART `100/6` vs `200/6`) |
| `CONS-B12` | L162, L199, L202 | Crisis Asmática — GEMA 2023, `SatO >92%`, budesonida c/20 min | Desalineado con `Asma - Crisis Asmática.md` (`last_fact_checked: 2026-05-19`: SatO₂ `93–95%`, sin budesonida c/20 min) | Alinear a GEMA 5.5 y cotejar budesonida en crisis grave en Fase 2 |
| `CONS-B13` | L332, L348–L350 | FA / ACOd | Rivaroxabán `FG 15–50` (es `15–49`, con alimentos, CI Child B/C); Apixabán omite `ClCr 15–29 → 2,5/12 h` (FT Eliquis) y choca con L332 en `FG <15`; Dabigatrán `>75–80a` y etiqueta comercial `ÚNICO FINANCIADO` | Alinear con `Rivaroxabán.md` (`2026-06-09`) y `FA.md` (`2026-11-10`); Dabigatrán/financiación → cotejo CIMA Fase 2 |
| `CONS-B14` | L396–L397 | TVP — Escala Wells | `<1` y `>2` dejan hueco en **Wells = 1 y 2** (también heredado en `TVP.md` L29–30, `last_fact_checked: 2026-04-20`) | Definir dicotómica (`<2` / `≥2`) o 3 niveles (`≤0` / `1–2` / `≥3`); cotejo Fase 2 |
| `CONS-B15` | L556, L562, L578–L579 | HDB — `HBA`, urea alta y Oakland | Typo `HBA→HDA`, línea de urea arrastrada de HDA y hueco en **Oakland = 8** (sin condiciones de alta) | Alinear con `HDB.md` (`last_fact_checked: 2026-06-09`: `≤8` solo si autolimitado y sin criterios ingreso) |
| `CONS-B16` | L594 | Obstrucción Intestinal — `Neostigmina 1.5-2mg/d` | Usada como procinético rutinario de intestino delgado | `Obstrucción Intestinal.md` (`last_fact_checked: 2026-04-21`) → mover a **Ogilvie** con monitorización cardíaca y atropina (cotejo Fase 2) |
| `CONS-B17` | L931, L934 | PBE — Secciones vacías | `Antibioterapia empírica` y `PROFILAXIS PBE` vacías | Volcar desde `Complicaciones de la Cirrosis Hepática.md` (`last_fact_checked: 2026-04-21`, L70–L84) |
| `CONS-B18` | L819, L825 | Pancreatitis Aguda — `/h` y CPRE `<12 h` | Falta `/h` en `1-3 ml/kg`; falta `<12 h si shock séptico` (y cotejar `hidromorfona` en España) | Alinear con `Pancreatitis Aguda.md` (`last_fact_checked: 2026-04-21`) |
| `CONS-B19` | L843–846, L852, L856 | Hipertransaminasemia — Índice R, `GOT/GPT >1`, `CBP` | Triple error conceptual propagado a `Hipertransaminasemia.md` (`last_fact_checked: 2026-04-21`, L26–28/69–72, L34/76, L38/80): cociente sin LSN, `GOT/GPT >1` (típico `>2`), `CBP` bajo GGT normal | Corregir en ambos archivos (`Índice R = (GPT/LSN)/(FA/LSN)`, `GOT/GPT >2`, quitar `CBP`) |
| `CONS-B20` | L1204–1206, L1232–1233 | Hiperpotasemia — Calcio e Insulina | Gluconato cálcico c/`30–60 min` (peligrosamente lento vs `5 min`), insulina `10–20 UI en 500 mL SG10%` en 60 min (vs `10 UI + 25 g glucosa bolo`), grave `>7` vs `>6,5` | `Hiperpotasemia.md` (*sin `last_fact_checked`*) → requiere cotejo Fase 2 |
| `CONS-B21` | L1255–1258 | Hiperglucemia Simple — Cetonemia | `<0.04 mmol/l` (hueco hasta 0,5), solapamiento en `0.9`, `>3` vs `≥3,0` | Alinear con `CAD.md` (`last_fact_checked: 2026-06-09`: `<0,6`, `≥3,0`); confirmar corte leve/mod en Fase 2 |
| `CONS-B22` | L1320–1321, L1333, L1344, L1378, L1400 | Código Sepsis — qSOFA / `SOFA >2` / Fascitis `Dapto` | Cribado qSOFA ≥2 aislado; `SOFA >2` (es `≥2`); `PAM 65` (es `≥65`); en fascitis necrotizante falta efecto antitoxina (`Clindamicina`/`Linezolid`) | *`SEPSIS 2026` sin `last_fact_checked`* → cotejo con `SEPSIS 2026.pdf` y `PROA FJD` (Fase 2) |

### 🟢 Moderados (`CONS-B23` a `CONS-B38`) y ⚪ Menores (`CONS-B39`)
- `CONS-B23` (L50): `FEVI deprimida/IC: SG10% 1.000ml + SGS 5%/0.9% 500ml` — ambiguo y riesgo de sobrecarga (*cotejo Fase 2*).
- `CONS-B24` (L105): `Prednisona 0.5mgkg/d` — falta `/` y `EPOC` (`2026-05-19`) recomienda pauta fija `40 mg/d × 5 d`; L107–108 omiten duración `5–7 d` PROA.
- `CONS-B25` (L271): `Acetazolamida 250/d` — falta `mg` y `ICA.md` (`2026-04-20`) cita `500 mg IV` (ADVOR).
- `CONS-B26` (L365, L367): reglas de puente Apixabán→Sintrom y Heparina→Rivaroxabán — *requiere cotejo CIMA (Fase 2)*.
- `CONS-B27` (L399, L428): Dímero D sin unidad ni edad `= 50`; PERC `SatO2 >95%` → `≥95%` (`TEP.md`, `2026-04-20`).
- `CONS-B28` (L534): `Terlipresina 2mg/4h IV` omite reducción a `1 mg/4 h` a las 48 h (`HDA.md`, `2026-06-08`).
- `CONS-B29` (L663): `Prednisona 1mg/kg/d IV` — la prednisona es oral (IV = **metilprednisolona**).
- `CONS-B30` (L666): megacolon tóxico `>5.5-6cm` vs `colon transverso ≥6 cm (Jalan)` (`Colitis Ulcerosa.md`, `2026-04-21`).
- `CONS-B31` (L749–751): enoxaparina profiláctica en `CrCL <30` sin dosis concreta (`20 mg/d`); *cotejo CIMA Fase 2*.
- `CONS-B32` (L918–919): ascitis `incrementar a 40mg/d` (→ *en escalones de*) y `Albúmina 8g/L` sin umbral (`>5 L`, *cotejo Fase 2*).
- `CONS-B33` (L1007): `Pinzar la SV 20-30 min` — `RAO.md` (*sin `last_fact_checked`*) anota que *no tiene evidencia* (*cotejo Fase 2*).
- `CONS-B34` (L1057): `Osmolaridad prerrenal >400` vs `>500 mOsm/kg` en `FRA.md` (*sin `last_fact_checked`; cotejo Fase 2*).
- `CONS-B35` (L1132, L1137): `SSH 3%` incluye `Na <125` sin exigir síntomas mod-graves; `hipocalcemia` listada en FR mielinólisis (*cotejo Fase 2*).
- `CONS-B36` (L1171): `Tolvaptán CI en Na <120` — *requiere cotejo FT Samsca (Fase 2)*.
- `CONS-B37` (L1193): corrección hipernatremia `0.5-1 mEq/L/h` vs `nunca >0.5 mEq/L/h` en `Hipernatremia.md` (*sin `last_fact_checked`; cotejo Fase 2*).
- `CONS-B38` (L1378): `láctico >36mg/dl` (= `4,0 mmol/L`) — añadir `(~4 mmol/L)` para evitar confusión con `>2 mmol/L` (L1321).
- `CONS-B39` (⚪ Menor): 20 erratas tipográficas/huecos (L113 `habituación`, L134 `CLÍNCIA`, L156 `600mg12h` y falta `)`, L164 `broncocosntricción`, L215, L224, L248, L266, L382, L525, L705, L727 `24-71H`, L763 `pneumocystis carinii`, L827, L851, L892, L909, L1137, L1147, L1193, L1201 dígito `5` huérfano, L1268 falta `)`). Además secciones vacías (`FÁRMACOS EII`, `TRATAMIENTO` FRA, `Escala de Wells`, `PESI`, `qSOFA`, `SOFA`, `SEMES`).

---

## Parte B — `50_Guardias/02 - Plantilla Policlínicas Urgencias.md`

### Integridad estructural
- **Sección duplicada íntegra:** `## COLECISTITIS (Llorente)` repetida en **L1608–L1639** y **L1641–L1672**.
- **Otros duplicados/truncamientos:** L131–132 (`Reposo vocal`), L144 (`Exploración física. Exploración física`), L196 (`Tratamiento al alta. Tratamiento al alta.`), L296–298 (`ANTIBIÓTICO SOLO SI` vacío), L369/371 (`Seguimiento y signos de alarma`), L1010 (frase truncada `MUY limitante y presenta`), L1082 (`fiebre, fiebre termometrada`).

### 🔴 Críticos (`CONS-P01` a `CONS-P06`)

- **CONS-P01 · Estreñimiento — `ENEMA CASEN 250mg` (error de unidad `mg` vs `mL`, propagado a `Estreñimiento Agudo.md`)**
  - **Ubicación:** `02` L1702.
  - **Texto literal:** `Si no es efectivo, administrar ENEMA CASEN 250mg.`
  - **Referencia:** `10_Patologias/05_Digestivo/Estreñimiento Agudo.md` (`last_fact_checked: 2026-04-21`) arrastra el mismo error en **L29 y L66**.
  - **Propuesta:** Corregir a **`ENEMA CASEN 250 mL`** en ambos archivos y añadir precaución en ERC/deshidratación/ancianos (cotejo CIMA Fase 2).

- **CONS-P02 · OMS y Rinosinusitis — `Oximetazolina (Rhinospray®)` (principio activo equivocado + máx. 5 d vs 3 d)**
  - **Ubicación:** `02` L238 y L294.
  - **Texto literal:** `Oximetazolina (Rhinospray®): 1-2 pulverizaciones en cada fosa cada 12 h, máximo 5 días.`
  - **Referencia:** `10_Patologias/10_ORL/Rinosinusitis Aguda.md` y `Otitis Media Serosa y Ototubaritis.md` (`fecha_revision: 2026-09-29`, *sin `last_fact_checked` YAML*, cotejadas con CIMA FT 39574/51889): Rhinospray® contiene **tramazolina** (NO oximetazolina) y tanto Rhinospray® como Respibien® limitan a **3 días**.
  - **Propuesta:** Separar principio activo y marca y bajar el límite a **máximo 3 días** (confirmar en CIMA Fase 2).

- **CONS-P03 · Crisis Hipertensiva — Unidades de alcohol 10× (`250cl` cerveza, `125cl` vino, `30cl` destilado)**
  - **Ubicación:** `02` L1265.
  - **Texto literal:** `Una unidad corresponde a 250cl de cerveza, 125cl de vino o 30cl de una bebida de mayor graduación.`
  - **Dictamen:** Error métrico evidente (`250 cL = 2,5 L`).
  - **Propuesta:** Corregir a **`250 mL`**, **`125 mL`** y **`30–35 mL`**.

- **CONS-P04 · Herpes Zóster — Omisión de interacción mortal de brivudina (±4 sem) y ajuste renal de valaciclovir**
  - **Ubicación:** `02` L900–L901.
  - **Texto literal:** `Brivudina 125 mg/24 h × 7 días (contraindicada en inmunodeprimidos y con 5-FU)` (y solo texto genérico `ajuste renal si TFG<50` para valaciclovir).
  - **Referencia:** `10_Patologias/13_Dermatologia/02_Infecciones_ITS/Herpes Zóster.md` (`last_fact_checked: 2026-08-02`).
  - **Propuesta:** Añadir prohibición con **todas las fluoropirimidinas (5-FU incluso tópico, capecitabina, tegafur, flucitosina) ±4 semanas**, embarazo/lactancia/menores y tabla explícita de ajuste renal de valaciclovir.

- **CONS-P05 · Cefalea / Migraña — Error aritmético de naproxeno (`1,5 × 550 mg = 775 mg`) y exceso diario**
  - **Ubicación:** `02` L1022.
  - **Texto literal:** `1 pastilla y ½ (775mg) y media hora después toma la ½ restante (275mg), es decir, 1100mg de dosis de choque y luego seguir posología si dolor.`
  - **Referencia:** `Migraña - Guía Terapéutica Completa.md` y `20_farmacos/Naproxeno.md` (*sin `last_fact_checked`; cotejo CIMA Fase 2*).
  - **Propuesta:** `1,5 × 550 mg = 825 mg` (no 775 mg) y no sumar `550 mg/12 h` si ya se tomaron `1.100 mg` el primer día.

- **CONS-P06 · Cefalea en racimos — Posible error `mg/µg` en octreotida (ya con comentario HTML) y `10 mg` intranasal de zolmitriptán**
  - **Ubicación:** `02` L1025.
  - **Texto literal:** `<!-- ⚠️ sin respaldo en vault: «octeótrido 100 mg sc» — casi seguro octreotida 100 µg sc (error mg/µg); verificar -->`.
  - **Referencia:** `20_farmacos/Zolmitriptán.md` (*sin `last_fact_checked`*, máx. IN 5 mg/24 h) y sin ficha de octreotida.
  - **Propuesta:** Cotejar ambos en CIMA (Fase 2); confirmar **`100 µg SC`** (nunca mg) y retirar el comentario HTML tras validar.

### 🟠 Altos (`CONS-P07` a `CONS-P20`)

| ID | Línea(s) | Tema | Discrepancia resumida | Jerarquía / Acción |
|---|---|---|---|---|
| `CONS-P07` | L158, L163 | Otitis Externa | `Cetraxal Plus` `2 mg/ml: 3 gotas/12 h` vs `3 mg/ml: 6 gotas/12 h` (FJD 2026); `ciprofloxacino 500 mg/12 h` vs `750 mg/12 h + cultivo` | `Otitis Externa.md` (*sin `last_fact_checked` YAML, FJD Oct 2026*) → cotejo CIMA/FJD 2026 Fase 2 |
| `CONS-P08` | L207–L208 | OMA | Gotas en perforación espontánea (`monodosis c/8 h` desaconsejado) y alergia sin fenotipar | `OMA.md` (*sin `last_fact_checked` YAML, FJD Oct 2026*) + `PROA - Infecciones Respiratorias.md` |
| `CONS-P09` | L104, L107, L112, L115 | Faringoamigdalitis | Contradicción interna Centor `≥3` vs `>3`, omite test rápido y `clindamicina 5 d` (PROA) vs `10 d` (Manual/CDC) | `Faringoamigdalitis Aguda.md` (`last_fact_checked: 2026-06-09`) y `Clindamicina.md` (`2026-06-09`) |
| `CONS-P10` | L433, L446 | Arteritis de la Temporal (ACG) | Perfil `Varón >50` (es más frecuente en **mujeres**) y bolos `metilprednisolona 1 g IV` para **toda** ACG | `Vasculitis - 1` (`last_fact_checked: 2026-04-21`) → estratificar VO `40–60 mg/d` vs IV `0,5–1 g × 3 d` si isquemia visual/SNC |
| `CONS-P11` | L605, L617, L620, L664, L667 | Crisis asmática / IRVA | `Prednisona 30 mg/d` (GEMA 5.5: **`50 mg/d`**); `Symbicort 6/160` / `Foster 6/200` MART; SMART pautado en broncoespasmo IRVA sin asma | `Asma - Crisis Asmática.md` (`2026-05-19`); concentraciones/Foster `100/6` → cotejo CIMA Fase 2 |
| `CONS-P12` | L700, L703–L705 | SAEPOC leve | `Prednisona 30 mg/d` (GOLD 2026: **`40 mg/d`**); `amoxi-clav 875/125 × 5–7 d` (PROA leve: **`500/125 × 5 d`**); criterios Anthonisen | `EPOC - Exacerbación y Manejo Agudo.md` (`2026-05-19`) + `PROA - Infecciones Respiratorias.md` |
| `CONS-P13` | L475, L481–484 | Bronquitis aguda | `amoxi 500/8 h` (PROA) vs `1 g/8 h` (`Bronquitis Aguda.md`, `2026-05-19`); `amoxi-clav`/`levo` fuera de PROA; `Algidol®` (codeína) sin precauciones | Visibilizar conflicto 500 mg vs 1 g, retirar `amoxi-clav`/`levo` rutinarios y añadir precaución codeína |
| `CONS-P14` | L368, L1181–1182 | Vértigo / Mareo | **9 días** de sulpirida (contradice L341 `NO >48 h` y FJD máx. 3 d); farmacos en VPPB; **sulpirida + metoclopramida** juntas | `Vértigo en Urgencias.md` (*sin `last_fact_checked` YAML, FJD Oct 2026*) → cotejo Fase 2 y eliminar pauta de 9 d |
| `CONS-P15` | L846, L851 | Urticaria aguda | Escalada ×4 de cetirizina (`40 mg/d`) e IM rutinario como alta estándar | `Urticaria aguda y crónica.md` (`last_fact_checked: 2026-08-02`) → `10 mg/24 h` VO y descartar anafilaxia si precisa parenteral |
| `CONS-P16` | L904, L934 | Herpes Zóster y Sarna | Cetirizina `c/6 h` (zóster) y `10 mg/12 h` (sarna) | `Herpes Zóster.md` y `Sarna - Escabiosis.md` (ambas `last_fact_checked: 2026-08-02`) → `10 mg/24 h` |
| `CONS-P17` | L1194, L1198, L1208–1209, L1239, L1241, L1256 | Crisis hipertensiva | Bolos orales repetidos cada 30 min de captopril/labetalol; umbral de retorno `>140/90` | `Hipertensión Resistente y Crisis Hipertensiva.md` (`2026-04-20`) → amlodipino/enalapril VO; alarma `≥180/110–120` o daño órgano |
| `CONS-P18` | L1278 | Dolor Torácico | `O2 con GN a 2 lpm (aunque sature bien)` | `SCA - Tratamiento Médico.md` (`2026-04-26`, ACC/AHA 2025 COR 3 No Benefit) → limitar a `SpO₂ <90%` |
| `CONS-P19` | L1523, L1575–1672 | Colangitis / Colecistitis | Metronidazol rutinario en vía biliar; contradicción `amoxiclav` (L1523) vs `ceftriaxona+metro`; `ictericia` y `drenaje biliar` copiados en colecistitis; **duplicado L1641–1672** | `Colangitis Aguda.md` y `Colecistitis Aguda.md` (`last_fact_checked: 2026-04-21`); eliminar duplicado |
| `CONS-P20` | L774 | PNA (nuevo, fuera de ITU-01..11) | Rx simple rutinaria (imagen inicial = eco); sin pauta alergia; `7 días` sin excluir varón febril (`≥14 d` EAU) | `Pielonefritis Aguda.md` (`last_fact_checked: 2026-09-20`) + `PROA ITU` |

### 🟢 Moderados (`CONS-P21` a `CONS-P29`) y ⚪ Menores (`CONS-P30` a `CONS-P33`)
- `CONS-P21` (L1443–1448): Síncope — Rx tórax/AS sistemáticas y omisión de ortostatismo y Tabla 6 (`Síncope.md`, `2026-05-20`).
- `CONS-P22` (L412–413): Monoartritis — prednisona `30 mg/d` vs `5–20 mg/d` en cabecera de `Monoartritis Aguda.md` (`2026-04-21`); añadir artrocentesis pre-ATB y ajuste renal/CYP3A4 colchicina.
- `CONS-P23` (L807, L813, L817): Cólico renoureteral — `Buscapina 10 mg IV`, duración tamsulosina y `"una cucharada"` de metoclopramida (*cotejo Fase 2*; límite 5 d EMA 2013).
- `CONS-P24` (L1517): RGE — `1/2 horas` ambiguo (también en `RGE.md`, `2026-04-21`) → cambiar a **`2–3 horas`**.
- `CONS-P25` (L923, L932–937): Sarna — `"no vesículas"`, `"mala higiene"`, precauciones permetrina/ivermectina y ventana 8 sem (`Sarna - Escabiosis.md`, `2026-08-02`).
- `CONS-P26` (L1213): Amlodipino `"evitar en BAV de alto grado"` (aplica a BCC no-DHP, *cotejo CIMA Fase 2*).
- `CONS-P27` (L1695, L1703–1704): `puntualsenna`, `CINITAPRIDA` sin dosis/mg, `Buscapina` en estreñimiento (propagado en `Estreñimiento Agudo.md`, `2026-04-21`; *cotejo CIMA Fase 2*).
- `CONS-P28` (L753): ITU — `Nitrofurantoína 100 mg/12 h` (formulación retard vs Furantoína® 50–100 mg/8 h) sin advertencia FG/G6PD/varón/embarazo (`ITU - Abordaje Inicial y Cistitis.md`, `2026-09-20`).
- `CONS-P29` (L895, L902–903): Herpes zóster — `2,5–3 L/d` fijos, metamizol alternado automático y gabapentinoides profilácticos (`Herpes Zóster.md`, `2026-08-02`).
- `CONS-P30` (⚪ L536): subtítulo erróneo `Neumonía atípica / paciente frágil`.
- `CONS-P31` (⚪ L1061, L1097): naproxeno en cefalea tensional/migraña (*sin `last_fact_checked`; cotejo Fase 2*).
- `CONS-P32` (⚪): Dolor ATM (`Yurelax`, `Robaxisal`), Laringitis (`Prednisona 30 mg × 3 d`) y Gripe (*sin `last_fact_checked`; cotejo Fase 2*).
- `CONS-P33` (⚪ L757–759, L868, L1200–1205, L1277): recambio sonda antes de urocultivo, analítica urticaria crónica, `Metamizol 2g oral` (aclarar vía/presentación) y `"tropos son de 0"` → hs-cTn 0 h/1 h.

---

## Parte C — Los 11 `MUST` (`30_Urgencias/MUST/`)

### 🔴 Críticos (`CONS-M01` a `CONS-M08`)

- **CONS-M01 · `MUST - Agitación Psicomotriz.md` L148 — `Lorazepam 1-40 mg IM cada 30-60 min` (errata ×10)**
  - **Texto literal:** `alternativamente 1-40 mg IM cada 30-60 min.` (y L149: `bolo de 8 mg y luego 10-30 mg/h`).
  - **Propagado desde:** `20_farmacos/Lorazepam.md` L46 y `10_Patologias/14_Psiquiatria/Delirium Tremens y Abstinencia Alcoholica.md` L127 (ambas *sin `last_fact_checked`*).
  - **Dictamen:** **Urgente · requiere cotejo con Schuckit NEJM 2014 / CIMA (Fase 2)** y corrección coordinada en los 3 archivos (`1–4 mg IM`).

- **CONS-M02 · `MUST - Cefalea.md` L159 — Dexametasona en meningitis bacteriana (`0,15 mg/kg/6 h` solo neumococo vs `10 mg IV/6 h` neumococo/Hib)**
  - **Texto literal:** `DEXAMETASONA 0,15 mg/kg IV cada 6 h durante 4 días... Mantenla solo si se confirma neumococo`.
  - **Referencia:** `Meningitis y Encefalitis.md` L125 y `01_Meningitis_bacteriana.md` L279/285 (`10 mg IV/6 h`, neumococo o *H. influenzae*/Hib); `20_farmacos/Dexametasona.md` L46 (`0.15 mg/kg`). *Todas sin `last_fact_checked`.*
  - **Dictamen:** Requiere cotejo con SEN 2025 / ESCMID 2016 / NICE NG240 / CIMA (Fase 2).

- **CONS-M03 · `MUST - Disnea.md` L150 — `amoxicilina/clavulánico 875/125 mg/8 h` en EPOC**
  - **Texto literal:** `→ Moderada con comorbilidad o grave: amoxicilina/clavulánico 875/125 mg/8 h o levofloxacino 500 mg/24 h × 5-7 días.`
  - **Referencia:** `EPOC - Exacerbación y Manejo Agudo.md` L79 (`last_fact_checked: 2026-05-19`) y `PROA - Infecciones Respiratorias.md` L45 (**PROA FJD 2023**) indican **`500/125 mg/8 h`**.
  - **Propuesta:** Corregir a `500/125 mg/8 h × 5-7 días`.

- **CONS-M04 · `MUST - Disnea.md` L189 — Anafilaxia refractaria: equivalencia `≈ 30-100 ml/h`**
  - **Texto literal:** `(1 mg en 100 ml SSF = 10 µg/ml; inicio 0,5-1 ml/kg/h ≈ 30-100 ml/h, con la mínima dosis eficaz, máximo 6 ml/kg/h — protocolo FJD/GALAXIA)`
  - **Referencia:** `30_Urgencias/Patologia_Aguda/Anafilaxia en Adultos.md` §4.5 L209–L234 (revisión focal 14-10-2026, *sin YAML `last_fact_checked`*) advierte explícitamente que `«30–100 mL/h» no es válida para todos los adultos` y pide `1 mL + 99 mL = 100 mL finales`.
  - **Propuesta:** Expresar volumen final de 100 mL y calcular por peso real (70 kg = 35–70 mL/h); consolidar YAML en Fase 2.

- **CONS-M05 · `MUST - Dolor Abdominal.md` L155 y L230 — Fluidoterapia agresiva en pancreatitis (`5-10 mL/kg/h` 12–24 h)**
  - **Texto literal:** `FLUIDOTERAPIA AGRESIVA PRECOZ (primeras 12-24 h): Ringer Lactato (preferido sobre SSF) a 5-10 mL/kg/h`.
  - **Referencia:** `Pancreatitis Aguda.md` L36 (`last_fact_checked: 2026-04-21`: **`5-10 ml/kg en la 1.ª hora, luego 1-3 ml/kg`**).
  - **Propuesta:** Sustituir por pauta moderada guiada por objetivos (riesgo grave de sobrecarga hídrica: 8,4–16,8 L/24 h para 70 kg).

- **CONS-M06 · `MUST - Dolor Abdominal.md` L147 (y L130) — Metronidazol rutinario en biliar + `ceftriaxona + Ringer Lactato`**
  - **Texto literal:** `ceftriaxona 2 g ± metronidazol 500 mg IV o amoxicilina-clavulánico 2 g/200 mg IV/8 h` (con `Ringer Lactato` en L130).
  - **Referencia:** `Colecistitis Aguda.md` (`2026-04-21`), `Colangitis Aguda.md` (`2026-04-21`) e `Infecciones Intraabdominales.md` (`2026-06-24`): **sin metronidazol salvo fístula bilioentérica**; `20_farmacos/Ceftriaxona.md` L26 (*sin `last_fact_checked`*): incompatible con soluciones cálcicas (Ringer Lactato).
  - **Propuesta:** `ceftriaxona 2 g/24 h IV` en monoterapia (metronidazol solo si fístula/anastomosis/stent/CPRE) y alerta de no coadministrar con RL en la misma línea (cotejar CIMA Fase 2).

- **CONS-M07 · `MUST - Fiebre sin Foco.md` L69 — Omisión de contraindicación de tacto rectal en neutropenia febril**
  - **Texto literal:** `...y según el caso tacto rectal y exploración genital/prostática.`
  - **Referencia:** `Neutropenia Febril.md` L19 y L42 (`last_fact_checked: 2026-06-24`: **tacto rectal contraindicado**).
  - **Propuesta:** Añadir excepción explícita en L69 y L168.

- **CONS-M08 · `MUST - Sepsis.md` L54 — Omisión de contraindicación de tacto rectal en neutropenia febril**
  - **Texto literal:** `...valora tacto rectal y exploración genital o perineal (gangrena de Fournier).`
  - **Referencia:** `Neutropenia Febril.md` L19 y L42 (`last_fact_checked: 2026-06-24`).
  - **Propuesta:** Añadir `(NUNCA tacto rectal en neutropenia febril)`.

### 🟠 Altos de los 11 `MUST` (`CONS-M09` a `CONS-M30`)

| ID | MUST | Línea(s) | Tema | Estado / Dictamen |
|---|---|---|---|---|
| `CONS-M09` | Agitación | L139–141 | Tiamina profilaxis (`100 mg/d` vs `500 mg 1-2×/d`) y Wernicke (`2–3 d` vs `5 d`) | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M10` | Cefalea | L163–164 | Alergia grave betalactámicos MBA (moxifloxacino aislado) y omisión cefotaxima/ceftazidima | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M11` | Cefalea | L172, L176 | TVC séptica en contexto MBA (anticoagular vs ESCMID 2016 no anticoagular en aguda) | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M12` | Cefalea | L129 | Dexametasona estatus migrañoso (`8 mg` vs `media 10 mg, 4–24 mg`) | *Sin `last_fact_checked`* → cotejo `Manual Cefaleas 2026.pdf` Fase 2 |
| `CONS-M13` | Cefalea | L127 | Sumatriptán VO máx. (`200 mg/d` vs `300 mg/d` en ficha fármaco) | *Sin `last_fact_checked`* → cotejo CIMA Fase 2 |
| `CONS-M14` | Disnea | L180, L185, L190 | Anafilaxia: intervalo IM `5–15 min` vs `5 min`, hidrocortisona `200` vs `200–500`, observación, estridor sin adrenalina neb. | Cotejo/consolidación FJD/GALAXIA/RCUK Fase 2 |
| `CONS-M15` | Dolor Abd. | L178, L190 | Pip-tazo en IIA grave `c/6–8 h` vs **`c/6 h`** | Alinear con `Infecciones Intraabdominales.md` (`2026-06-24`) |
| `CONS-M16` | Dolor Abd. | L158 | Pancreatitis con colangitis CPRE `<24 h` vs `<72 h (<12 h si shock)` | Conflicto entre 2 notas `2026-04-21` → cotejo Manual/TG18 Fase 2 |
| `CONS-M17` | Dolor Torácico | L51 | SCA atípico `~30–40%` vs `Hasta el 80%` en `SCA - Evaluación Inicial` (`2026-04-26`) | Cotejo `ACC/AHA 2025` Fase 2 |
| `CONS-M18` | Déficit Neurol. | L168–176 | Estatus epiléptico: valproato (`3.000` vs `2.000`), fenitoína (`1.500` vs `1.000`), falta clonazepam IV | *Sin `last_fact_checked`* → cotejo SEN 2023/CIMA Fase 2 |
| `CONS-M19` | Déficit Neurol. | L120, L125–126 | Ictus: TA `220/120` vs `220/110`, HBPM `<24 h` vs `<48 h`, ventana 9 h DWI/FLAIR | *Sin `last_fact_checked`* → cotejo SEN/ESO/AHA Fase 2 |
| `CONS-M20` | Déficit Neurol. | L160 | Compresión medular: `dexametasona` vs `metilprednisolona 30 mg/kg/d` | *Sin `last_fact_checked`* → cotejo Fase 2 (maligna vs inflamatoria) |
| `CONS-M21` | Déficit Neurol. | L73, L191 | HINTS `~94%` sin advertir requisitos de examinador formado ni HINTS-plus | `Vértigo en Urgencias.md` (2026-09-29, *sin YAML*) → matizar y añadir HINTS-plus |
| `CONS-M22` | Fiebre sin Foco | L170 | **Linezolid** sugerido en infección de CVC (neutropenia febril) | `Neutropenia Febril.md` (`2026-06-24`): **NO linezolid** en CVC |
| `CONS-M23` | Fiebre sin Foco | L149 | Ajuste renal meropenem grave mezclado (`26–50: 1 g/12 h`, falta `10–25`) | **`PROA - Betalactámicos`** L157: grave (I) `26–50 → 2 g/12 h; 10–25 → 1 g/12 h; <10 → 1 g/24 h` |
| `CONS-M24` | Fiebre sin Foco | L140 | EPOC `amoxi/clav 875/125 mg/8 h` | **`PROA - Infecciones Respiratorias`** L45–46 → **`500/125 mg/8 h`** |
| `CONS-M25` | Fiebre sin Foco | L15 | Umbral lactato UCI `≥4` vs `>2 mmol/L` (y faltan TAS/TAM/diuresis) | *Sin `last_fact_checked`* → cotejo Manual 12 Oct Fase 2 |
| `CONS-M26` | Fiebre sin Foco | L121 | MBA alergia grave: moxifloxacino atribuido erróneamente a `[VAULT: Meningitis y Encefalitis]` | *Sin `last_fact_checked`* → cotejo Fase 2 y corregir atribución |
| `CONS-M27` | Fiebre sin Foco | L118 | Vancomicina empírica MBA planteada como condicional vs 1.ª línea en España | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M28` | Fiebre sin Foco | L81 | TC previo a PL: `SOLO si ... (GCS <12)` vs NICE `≤9` / ESCMID `<10` + papiledema/coagulopatía | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M29` | Sepsis | L103–104 | Metronidazol rutinario en foco biliar | Alinear con 3 notas `last_fact_checked` (solo si fístula/stent/anastomosis) |
| `CONS-M30` | Sepsis | L109–110 | MBA: omite vancomicina empírica, frecuencia `c/6 h × 4 d` dexametasona, etilismo/embarazo | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M31` | Sepsis | L90, L157 | Falta alerta `ceftriaxona + Ringer Lactato` (misma vía) | *Sin `last_fact_checked`* → cotejo CIMA Fase 2 |
| `CONS-M32` | Sepsis | L112–113 | Falta alerta de sinergia nefrotóxica `pip-tazo + vancomicina` | *Sin `last_fact_checked`* → cotejo CIMA Fase 2 |
| `CONS-M33` | Síncope | L16, L85 | `QRS preexcitado` como criterio mayor y omisión de bloqueo rama/HVI/ondas Q | `Síncope.md` (`2026-05-20`) → mover preexcitación a menores y añadir BRI/HVI/Q |
| `CONS-M34` | Síncope | L159 | `INGRESO: cualquier dato de ALTO riesgo (Tabla 6)` | `Síncope.md` (`2026-05-20`) y `Síntesis` (`2026-10-30`): decidir según **Tabla 7** |
| `CONS-M35` | SCA (Confusional) | L78 | Tiamina `100 mg` en sospecha de Wernicke (riesgo infradosificación vs `200–500 mg × 3/d`) | *Sin `last_fact_checked`* → cotejo Fase 2 |
| `CONS-M36` | SCA (Confusional) | L87, L89 | Haloperidol `20–30 min` vs `≥1 h` (`Agitacion Psicomotriz`, `2026-06-09`) y falta alerta **olanzapina IM + BDZ IM** | Alinear alerta olanzapina+BDZ (`≥1 h`) y cotejar intervalo delirium en Fase 2 |

*(Nota: la tabla de arriba agrupa 28 IDs `CONS-M09`..`CONS-M36`, desglosados por MUST.)*

### 🟢 Moderados y ⚪ Menores de los 11 `MUST` (síntesis)
- **Agitación:** contradicción interna intervalo antipsicótico (`L113` 1 h vs `L128` 20–30 min vs `L153` 30–60 min); cronología abstinencia y dosis diazepam en `L121`.
- **Cefalea:** prednisona en racimos (`60–100` vs `60 mg/d`), manitol/dexametasona en HTIC, ACG sin afectación visual quitar `(1 mg/kg/día)` (`Vasculitis - 1`, `2026-04-21`), errata `L38` (`ACOMPAÑANTESNo`), `paracetamol` HSA coherencia con `MUST - Déficit Neurológico`, clorpromazina (*cotejo Fase 2*).
- **Disnea:** `SpO₂ <90%` (L128) → `<92%` (`ICA.md`, `2026-04-20`); criterios GOLD 2026 EPOC + GNAF 1.ª línea; `pH <7,25` (L16) → separar `≤7,35` VMNI de `<7,25` IOT; furosemida `1.000 mg/d` ERC grave; `L182` falta `/h`.
- **Dolor Abdominal:** `Mg²⁺`/evitar opiáceos/ventana 24–48 h obstrucción (`2026-04-21`); lipasa diabéticos ×5 VN; hidromorfona (*cotejo Fase 2*); profilaxis apendicitis vs peritonitis; TG18 criterios locales.
- **Dolor Torácico:** enoxaparina topes `100/75 mg` y aPTT `50–70 s` con fibrinólisis; CI fibrinólisis `cirugía IC <2 meses` (`2026-04-26`); Sgarbossa modificado de Smith; SAA (urapidilo CI en EAo); pericarditis (`subagudo`/`trauma`); taponamiento (triaje ESC 2025); errata `fibriniliza` (×3); alteplasa `off-label`.
- **Déficit Neurológico:** trombectomía `mRS 0–1` vs `<3`, NIHSS rangos, DAPT en AIT/ictus leve, HIC (`TAS <130`, protamina, volumen lobar), HSA (`paracetamol`, `TAS`, `PL >6 h`), GBS (`NUNCA corticoides`).
- **Fiebre sin Foco:** dexametasona MBA (`H. influenzae`/margen post-ATB); levofloxacino IV NAC `24 h` vs `12 h`; atribución `amox-clav` en `PROA IPPB`; *Vibrio vulnificus* atribución `PROA IPPB`; observación `≥12 h` PNA (salvedad histórica); definición neutropenia febril (`2026-06-24`); nota ATS 2025 NAC; colangitis `<6 h` vs `<24 h`; cefepime `FG 11–29`; antitérmicos SSC 2026 Rec. 80.
- **Mareo y Vértigo:** proporción ictus en SVA (`~10%` vs `hasta 25%`); recurrencia VPPB (`~36% / 4 a` vs `~30% / 1 a`); protocolo ortostatismo (`1 y 3 min` vs `3 min`, `5 min` supino). *(Desviaciones de formato detalladas en `04_Estructura_Enlaces_Inbox.md`.)*
- **Sepsis:** clindamicina `600–900 mg/8 h` / linezolid `600 mg/12 h` en necrosante (`2026-06-09`); notas desactualizadas detectadas (`Shock.md` vasopresina `0,04` y `Noradrenalina.md` CVC; `Piperacilina-Tazobactam.md` FG `<20`); formato 7 bloques + wikilinks en L146.
- **Síncope:** ortostatismo `5 min` supino / `≥30` si HTA supina / STPO 10 min; fludrocortisona (`0,05–0,2` reflejo vs `0,1–0,3` HO); ECG `≤10 min` + incontinencia 10–20% + caída sin testigos; `Hto <30%` atribución San Francisco; calificativos Tabla 6; marcapasos transcutáneo; QTc; lidocaína `en 4 min`.
- **Síndrome Confusional Agudo:** `ÚNICA excepción` BDZ (faltan crisis/toxíndromes y lorazepam en hepatopatía); omisión de `Mg` en analítica básica (L55).

---

## Bugs heredados detectados en `10_Patologias/` (al margen de `02`/`03`/`MUST`)

1. `10_Patologias/05_Digestivo/Colitis Ulcerosa.md` (`last_fact_checked: 2026-04-21`): `Vitamina D 400-800 mg/d` (L67, L111, L173, L221) y `Prednisona ... IV` (L13, L71, L109, L179, L219).
2. `10_Patologias/05_Digestivo/Complicaciones de la Cirrosis Hepática.md` (`last_fact_checked: 2026-04-21`): `Cr <1 mg/dl` en profilaxis SHR de PBE (L78, L148).
3. `10_Patologias/05_Digestivo/Estreñimiento Agudo.md` (`last_fact_checked: 2026-04-21`): `ENEMA CASEN 250mg` (L29, L66), `puntualsenna` (L21, L59), `Buscapina` en estreñimiento.
4. `10_Patologias/05_Digestivo/Hipertransaminasemia.md` (`last_fact_checked: 2026-04-21`): `Cociente GPT/FA` sin LSN (L26–28, L69–72), `GOT/GPT >1` (L34, L76), `CBP` bajo GGT normal (L38, L80).
5. `10_Patologias/01_Cardio/Trombosis Venosa Profunda (TVP).md` (`last_fact_checked: 2026-04-20`): Wells sin valores 1–2 (L29–30).
6. `10_Patologias/04_Neumologia/Broncoespasmo en IRVA.md` (*sin `last_fact_checked`*): `Formoterol/Budesonida (6/160)` y `Foster (6/200)` (L37–38).
7. `10_Patologias/05_Digestivo/Reflujo Gastroesofágico (RGE).md` (`last_fact_checked: 2026-04-21`): `1/2 horas` ambiguo.

---

## Checkboxes de aprobación (por bloque)

- [x] **Bloque P0 · Críticos de `03` (`CONS-B01` a `CONS-B09`)** + propagación a `Colitis Ulcerosa.md` y `Complicaciones de la Cirrosis Hepática.md`
- [x] **Bloque P0 · Críticos de `02` (`CONS-P01` a `CONS-P06`)** + propagación a `Estreñimiento Agudo.md` + eliminar duplicado `COLECISTITIS`
- [x] **Bloque P0 · Críticos de `MUST` (`CONS-M01` a `CONS-M08`)**
- [ ] **Bloque P1 · Altos de `03` (`CONS-B10` a `CONS-B22`)** + propagación a `Hipertransaminasemia.md` y `TVP.md`
- [ ] **Bloque P1 · Altos de `02` (`CONS-P07` a `CONS-P20`)**
- [ ] **Bloque P1 · Altos de `MUST` (`CONS-M09` a `CONS-M36`)**
- [ ] **Bloque P2 · Moderados y menores (`03`, `02` y `11 MUST`)**

**Navegación:** [[00_Inbox/AUDITORIA_VAULT_2026-12-20/00_INDEX|Índice Auditoría 2026-12-20]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/02_Farmacos|02 Fármacos]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/03_Fuentes_y_FactCheck|03 Fuentes]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/04_Estructura_Enlaces_Inbox|04 Estructura]]
