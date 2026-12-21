---
tags: [auditoria, mantenimiento, farmaco]
fecha: 2026-12-20
estado: pendiente de revisión
ambito: 20_farmacos (143 fichas)
description: Auditoría estructural y farmacológica offline de 20_farmacos/ (plantilla CLAUDE.md, interacciones, ajuste renal, discrepancias críticas y fármacos ausentes).
---

# 02 — Auditoría de `20_farmacos/` (143 fichas)

> [!info] Alcance
> - **Auditoría 100 % offline/local:** contrastada frente a `CLAUDE.md`, los 11 `MUST`, `50_Guardias/02`, `50_Guardias/03` y `30_Urgencias/Patologia_Aguda/`.
> - Todo dato sin respaldo en el vault o en `Libros y referencias/` queda marcado como **`pendiente de cotejo CIMA (Fase 2)`**.

## 1. Métricas exactas (`N = 143` fichas)

| Indicador | Fichas | % | Observación |
|---|---:|---:|---|
| Cita `CIMA` / `AEMPS` | 138 | 96,5 % | Faltan 5: `AINEs`, `Diazepam`, `Haloperidol`, `ISRS`, `Lorazepam` |
| `**Clase:**` presente | 137 | 95,8 % | Faltan las 6 fichas del Bloque 1 |
| `**Fuente:**` presente | 133 | 93,0 % | Faltan 10 (6 de Bloque 1 + `Finerenona`, `Metformina`, `Sacubitrilo-Valsartan`, `iDPP4`) |
| `## 🔗 Relacionados` presente | 124 | 86,7 % | Faltan 19 (5 de Bloque 1 + 14 fichas nuevas: `Amitriptilina`, `Dulaglutida`, `Dupilumab`, `Eptinezumab`, `Erenumab`, `Fluconazol`, `Fremanezumab`, `Galcanezumab`, `Liraglutida`, `Loperamida`, `Mepolizumab`, `Rituximab`, `Sumatriptán`, `Tocilizumab`) |
| Menciona ajuste renal / FG / diálisis | 104 | 72,7 % | **39 fichas sin mención renal** (incl. `Amiodarona`, `Apixabán`, `Bisoprolol`, `Carbamazepina`, `Flecainida`, `Fluconazol`, `Hidroxicloroquina`) |
| Menciona `CYP` / `inductor` / `inhibidor` / `interacción` | 63 | 44,1 % | Solo **38 (26,6 %)** usan la palabra `interacción` |
| Menciona embarazo / lactancia | 47 | 32,9 % | **96 fichas sin mención** |
| Tiene `last_fact_checked` en YAML | **22** | **15,4 %** | **121 fichas (84,6 %) sin `last_fact_checked`** |
| Incumple algún requisito de plantilla `CLAUDE.md` | **24** | **16,8 %** | **6 estructurales graves** (rompen `/dosis` e `/interaccion`) + **18 menores** |

*(Las 22 fichas con `last_fact_checked`: `Atorvastatina`, `Clindamicina`, `Cotrimoxazol`, `Doxiciclina`, `Evolocumab`, `Ezetimibe`, `Finerenona`, `Fosfomicina`, `Heparina`, `Inclisirán`, `Itraconazol`, `Linezolid`, `Magnesio`, `Metformina`, `Metronidazol`, `Nebivolol`, `Propranolol`, `Quelantes de K+`, `Rivaroxabán`, `Rosuvastatina`, `Sacubitrilo-Valsartan`, `iDPP4`.)*

---

## 2. Bloque 1 — Las 6 fichas fuera de plantilla `CLAUDE.md` (`FARM-01` a `FARM-06`)

Plantilla esperada para `/dosis` e `/interaccion`: `**Clase:**`, `**Fuente:**`, `## 1. Mecanismo de Acción`, `## 2. Indicaciones Clínicas Principales`, `## 3. Contraindicaciones y Precauciones`, `## 4. Reacciones Adversas (RAM) Frecuentes`, `## 5. Posología y Administración`, `## 🔗 Relacionados`.

| ID | Archivo | `last_fact_checked` | CIMA | Faltas de plantilla / impacto `/dosis` e `/interaccion` | Hallazgos clínicos clave |
|---|---|---|---|---|---|
| `FARM-01` | `AINEs.md` | NO | NO | Faltan `**Clase:**`, `**Fuente:**`, `## 1.`–`## 5.` canónicos, `## 🔗 Relacionados`. **Rompe mapeo** | 🟠 Omite interacciones (litio, triple whammy, ISRS, MTX), FG/ClCr y embarazo. Discrepancias: dexketoprofeno techo VO 25 vs IV 50 mg (`02`/`MUST`); ketorolaco `10–15` vs `30 mg IV`; ibuprofeno `≤1.200` vs `1.800 mg/d` (`02`). *Cotejo CIMA Fase 2.* |
| `FARM-02` | `Diazepam.md` | NO | NO | Faltan `**Clase:**`, `**Fuente:**`, `## 1.`–`## 5.`, `## 🔗 Relacionados`. **Rompe mapeo** | 🟠 Faltan CYP3A4/2C19, alcohol, flumazenilo; ajuste renal solo cualitativo; omite dosis IV en **estatus epiléptico** (`MUST - Déficit Neurológico.md` L169: `0,15 mg/kg IV`). *Cotejo CIMA Fase 2.* |
| `FARM-03` | `Haloperidol.md` | NO | NO | Faltan `**Clase:**`, `**Fuente:**`, `## 1.`–`## 5.`, `## 🔗 Relacionados`. **Rompe mapeo** | 🔴 **`máx. 100 mg/24 h` VO/SC/IV** (L37–39; propagado a `MUST - Agitación` L121 y `Agitacion Psicomotriz` L89). 🟠 Omite Parkinson en CI, QTc/CYP/litio/biperideno, embarazo y dosis baja delirium (`0,5–1 mg`). *Cotejo CIMA Fase 2.* |
| `FARM-04` | `ISRS - Inhibidores Selectivos de la Recaptacion de Serotonina.md` | NO | NO | Faltan `**Clase:**`, `**Fuente:**`, `## 1.`–`## 5.`, `## 🔗 Relacionados`. Nota de 5 moléculas sin subfichas | 🟠 Afirma citalopram/escitalopram **"Contraindicado en ancianos"** (L41–42; propagado a `Trastorno Depresivo Mayor` e `Intento Autolitico`) — verificar reducción de máx. (20/10 mg) en CIMA Fase 2. Omite AINEs/anticoag., CYP2D6, SIADH/hiponatremia, ajuste renal, embarazo, fluvoxamina. |
| `FARM-05` | `Lorazepam.md` | NO | NO | Faltan `**Clase:**`, `**Fuente:**`, `## 1.`–`## 5.`, `## 🔗 Relacionados`. **Rompe mapeo** | 🔴 **L46: `1-40 mg IM cada 30-60 min`** (errata ×10; propagada a `MUST - Agitación` L148 y `Delirium Tremens` L127). 🟢 Contradicción interna embarazo (L27/58 vs L73); omite estatus epiléptico y vía SL (`Orfidal®`). *Cotejo CIMA Fase 2.* |
| `FARM-06` | `Quelantes de K+.md` | `2026-04-23` | SÍ | Faltan `**Clase:**`, `**Fuente:**`; encabezados desplazados (`Posología` en `## 6.`, `CI` en `## 7.`). **Rompe `/dosis` e `/interaccion`** | 🔴 **L41 atribuye contraindicación de sorbitol/necrosis colónica a `Patiromer (Veltassa®)`** (error de columna; corresponde a SPS/Resincalcio). 🟠 Separación `≥3 h` aplicada también a Lokelma (*cotejo CIMA Fase 2*). ⚪ Enlaces rotos `[[Enalapril]]`/`[[Losartán]]`. |

### Fichas con incumplimiento estructural menor (`FARM-07`, 18 fichas + 2 invertidas)
- **Secciones invertidas (`## 1. Posología` ↔ `## 5. Mecanismo`):** `Rivaroxabán.md` (`2026-06-09`) y `Heparina.md` (`2026-06-09`).
- **Sin `**Fuente:**` en cuerpo (4):** `Finerenona.md`, `Metformina.md`, `Sacubitrilo-Valsartan.md`, `iDPP4.md` (sí tienen `last_fact_checked`).
- **Sin `## 🔗 Relacionados` (14):** `Amitriptilina`, `Dulaglutida`, `Dupilumab`, `Eptinezumab`, `Erenumab`, `Fluconazol`, `Fremanezumab`, `Galcanezumab`, `Liraglutida`, `Loperamida`, `Mepolizumab`, `Rituximab`, `Sumatriptán`, `Tocilizumab`.
- **Encabezado duplicado:** `Insulina.md` L48 y L52 (`## 🔗 Relacionados` repetido).

---

## 3. Bloque 2 — Auditoría de 19 fármacos de alto riesgo de guardia

### Hallazgos 🔴 Críticos (`FARM-08` a `FARM-12`)

- **FARM-08 · Falta ficha de `Acenocumarol (Sintrom®)` (1/19 ausente)**
  - No existen `Acenocumarol.md`, `Sintrom.md`, `Warfarina.md` ni ficha de AVK pese a referenciarse repetidamente en `03` (L363–368, L505, L572) y `MUST - Déficit Neurológico.md` (L138). *Pendiente de creación con CIMA (Fase 2).*

- **FARM-09 · `Adrenalina.md` L40 vs `Shock.md` L51 — discrepancia 10× en perfusión IV**
  - `Adrenalina.md` L40: `Perfusión IV de mantenimiento de 0.05 a 0.5 mcg/kg/min.`
  - `30_Urgencias/Patologia_Aguda/Shock.md` L51: `Bajas: 0,005 - 0,02 µg/kg/min, IV · Altas: > 0,03 µg/kg/min, IV`.
  - Además, `Adrenalina.md` L36 no advierte claramente la dilución `1:10.000` frente a `1:1.000` ni el riesgo de bolo IV con pulso; intervalo IM `5 min` vs `5–15 min` (`MUST - Disnea` / `Shock.md`); omite interacciones (betabloqueantes/glucagón, IMAO, ATC). *Pendiente de cotejo CIMA (Fase 2).*

- **FARM-10 · `Noradrenalina.md` L23, L33 — exige CVC exclusivo y usa expresión «bolo perfusional»**
  - `Noradrenalina.md` L23/33: `EXCLUSIVAMENTE mediante bomba de perfusión continua por Vía Venosa Central (CVC).` Contradice `MUST - Sepsis.md` (L91, L153) y `MUST - Fiebre sin Foco.md` (L104) (SSC 2026 permite vía periférica precoz).
  - L34 dice `bolo perfusional inicial` (debe ser **perfusión inicial**).
  - Diluyente discrepante: `Noradrenalina.md` / `MUST - Dolor Torácico` usan `SG 5%`, mientras `Shock.md` L50 usa `SS 0,9%`. *Pendiente de cotejo CIMA (Fase 2).*

- **FARM-11 · `Valproato.md` L48 vs `MUST - Déficit Neurológico.md` L174 — carga IV `15 mg/kg` vs `40 mg/kg`**
  - `Valproato.md` L48: `Bolo IV: 15 mg/kg lento (≥ 10 min); mantenimiento: 1 mg/kg/hora.`
  - `MUST - Déficit Neurológico.md` L174: `ácido valproico 40 mg/kg IV (máx. 3.000 mg) en 10 min`.
  - 🟠 Además **omite la interacción crítica con carbapenémicos** (meropenem, ertapenem, imipenem → caída drástica de niveles), enfermedades mitocondriales/POLG y porfiria hepática. *Pendiente de cotejo CIMA (Fase 2).*

- **FARM-12 · `Nitroglicerina.md` L36 — error aritmético `mcg/min` → `mg/h`**
  - Texto literal: `Inicio habitual en 5 a 10 mcg/minuto o 0.25 a 0.5 mg/hora.` (5–10 µg/min × 60 = **`0,3–0,6 mg/h`**).
  - 🟠 Omite `avanafilo (12 h)` / `vardenafilo (24 h)`, estenosis aórtica severa y dilución estándar. *Pendiente de cotejo CIMA (Fase 2).*

### Hallazgos 🟠 Altos en los otros 13 fármacos revisados (`FARM-13`)

| Fármaco | `last_fact_checked` | Interacciones / Renal / Discrepancias clave (*cotejo CIMA Fase 2*) |
|---|---|---|
| `Apixabán.md` | NO | Sin interacciones CYP3A4/P-gp; falta `FG <15`/HD y contraste con `FA.md`/`03`; faltan antídoto (andexanet/CCP) y puentes |
| `Rivaroxabán.md` | `2026-06-09` | Secciones 1↔5 invertidas; sin interacciones CYP3A4/P-gp/AINEs; `ClCr 15–49` vs `03` `15–50`; falta detalle HD |
| `Dabigatrán.md` | NO | Sin interacciones (verapamilo, dronedarona, ketoconazol, amiodarona, rifampicina); falta `FG 30–50`, dosis reducida TVP/TEP y hepatopatía >2× LSN |
| `Edoxabán.md` | NO | P-gp genérico (sin listar ciclosporina/dronedarona/ketoconazol/eritromicina); omite `ClCr >95 mL/min`; ajuste hepático impreciso; `<60 kg` vs `≤60 kg` |
| `Enoxaparina.md` | NO | Choca con `Heparina.md` L36 sobre HBPM en `FG <30`; falta profilaxis `FG <30` (`20 mg/d`), HD, pauta STEMI `≥75 a`, embarazo y protamina |
| `Heparina.md` | `2026-06-09` | Secciones 1↔5 invertidas; niega respaldo del vault al bolo SCA `60–70 UI/kg` (sí está en `MUST - Dolor Torácico` L125); protamina máx. `100 mg` vs `50 mg` (`MUST - Déficit Neurológico` L141); sin interacciones |
| `Amiodarona.md` | NO | Falta perfusión mantenimiento `900–1.200 mg/24 h` y carga TV estable (`5 mg/kg`); omite CI **FA preexcitada/WPW** y nota FT IV en hipotensión/IC; errata `Sed` (L37) |
| `Flecainida.md` | NO | **Sin ajuste renal (`ClCr <35 mL/min`)**; sin interacciones (CYP2D6, amiodarona, flutter 1:1); infusión `10–30 min` vs `10 min`; sin embarazo |
| `Digoxina.md` | NO | Sin interacciones farmacocinéticas (amiodarona, verapamilo, macrólidos, espironolactona); sin digoxinemia terapéutica, corte renal ni HD; falta antídoto **Fab antidigoxina** |
| `Adenosina.md` | NO | Falta CI explícita en FA preexcitada/QRS ancho irregular; discrepancia dosis `3–6–12 mg` vs 3.er bolo `18 mg` AHA; sin nota de trasplante cardíaco/vía central |
| `Insulina.md` | NO | HiperK `10 UI + 50 mL SG50% bolo` vs `03` `10–20 UI en 500 mL SG10% 60 min`; CAD `<250` vs `<200` (`03`) y `K⁺ <3,5` vs `<3,3` (`03`); falta SHH `<300` y ajuste renal |
| `Midazolam.md` | NO | Sin CYP3A4; dice `Ajuste renal: Sin ajuste` (en perfusión prolongada se acumula α-hidroximidazolam glucurónido); embarazo L21 requiere cotejo CIMA; falta condición `>40 kg` en estatus |
| `Morfina.md` | NO | Rango bolo `2–5 mg` ligeramente superior a MUST (`2–4 mg`); omite interacción retraso absorción **P2Y12**; ajuste renal solo cualitativo; sin embarazo; cita ESC 2022 vs 2021 |
| `Litio.md` | NO | Cita `300 mg/8–12 h` (en España **Plenur® = 400 mg LP**); omite ISRS, metronidazol, carbamazepina/haloperidol, iSGLT2; criterios diálisis incompletos |

---

## 4. Ranking de fármacos críticos ausentes en `20_farmacos/` (`FARM-14`)

*(Excluidos falsos ausentes por nombre distinto o alias: `AAS` → `Aspirina`, `dexametasona` → `Dexametasona`, `piperacilina` → `Piperacilina-Tazobactam`, `sacubitrilo` → `Sacubitrilo-Valsartan`.)*

### A. Enlazados activamente con `[[...]]` rotos en el vault (Top 18)

| Ocurrencias `[[...]]` | Fármaco | Uso principal / carpetas | Prioridad Fase 2 |
|---:|---|---|---|
| 8× | `[[Labetalol]]` | Emergencia hipertensiva, preeclampsia, ictus | 🔴 P1 |
| 7× | `[[Nicardipino]]` | Emergencia hipertensiva IV | 🔴 P1 |
| 6× | `[[Enalapril]]` | HTA, IC, CRM | 🔴 P1 |
| 5× | `[[Urapidilo]]` | Emergencia hipertensiva / SAA | 🔴 P1 |
| 4× | `[[Nitroprusiato]]` | Emergencia hipertensiva / SAA | 🟠 P1 |
| 3× | `[[Hidralazina]]` | HTA embarazo / emergencia | 🟠 P2 |
| 3× | `[[Clopidogrel]]` | SCA, ictus/AIT, DAPT | 🔴 P1 |
| 3× | `[[Losartán]]` | HTA, CRM | 🟠 P2 |
| 3× | `[[Montelukast]]` | Asma | 🟢 P3 |
| 3× | `[[Budesónida]]` | Asma, EPOC | 🟠 P2 |
| 2× | `[[Esmolol]]` | SAA / emergencia HTA | 🟠 P2 |
| 2× | `[[Ticagrelor]]` | SCA | 🔴 P1 |
| 2× | `[[Atenolol]]` | SCC, HTA | 🟢 P3 |
| 2× | `[[Quetiapina]]` | Agitación, delirium, psiquiatría | 🟠 P2 |
| 1× | `[[Prasugrel]]`, `[[Fondaparinux]]`, `[[Bivalirudina]]`, `[[Verapamilo]]`, `[[Diltiazem]]`, `[[Ivabradina]]`, `[[Ranolazina]]`, `[[Clevidipino]]`, `[[Idarucizumab]]`, `[[Ondansetrón]]`, `[[Cefazolina]]`, `[[Beclometasona]]`, `[[Mepivacaína]]` | Cardio / Urgencias / Infecciosas / Anestesia | 🟠 P2 / 🟢 P3 |

### B. Muy citados en texto plano en `11 MUST` + `02` + `03` sin ficha en `20_farmacos/` (Top 16)

| Menciones | Archivos | Fármaco | Prioridad sugerida |
|---:|---:|---|---|
| 16× | 3 | `Tiamina` (Wernicke / abstinencia alcohólica) | 🔴 P1 |
| 11× | 5 | `Labetalol` (también en `[[...]]` arriba) | 🔴 P1 |
| 10× | 4 | `Ondansetrón` | 🟠 P2 |
| 8× | 4 | `Omeprazol` | 🟠 P2 |
| 8× | 3 | `Daptomicina` | 🟠 P2 |
| 7× | 2 | `Budesónida` | 🟠 P2 |
| 6× | 4 | `Verapamilo` | 🟠 P2 |
| 6× | 4 | `Moxifloxacino` | 🟠 P2 |
| 6× | 3 | `Urapidilo` | 🔴 P1 |
| 6× | 3 | `Tamsulosina` | 🟢 P3 |
| 6× | 3 | `Ketorolaco` | 🟠 P2 |
| 6× | 2 | `Sulpirida` | 🟠 P2 |
| 5× | 2 | `Olanzapina`, `Beclometasona`, `Aztreonam` | 🟠 P2 |
| 5× | 1 | `Prasugrel` | 🟠 P2 |
| — | — | `Acenocumarol (Sintrom®)` (ver `FARM-08`), `Clonazepam`, `Levetiracetam`, `Fenitoína`, `Vasopresina`, `Terlipresina`, `Risperidona`, `Aripiprazol`, `Aciclovir`, `Vitamina K`, `Andexanet alfa`, `Protamina`, `Brivudina`, `Tramadol` | 🔴/🟠 según urgencia |

---

## Checkboxes de aprobación

- [x] **P0 · Corregir críticos (`FARM-03` Haloperidol, `FARM-05` Lorazepam, `FARM-06` Quelantes sorbitol, `FARM-09` Adrenalina/Shock, `FARM-10` Noradrenalina, `FARM-11` Valproato, `FARM-12` Nitroglicerina)** tras cotejo CIMA Fase 2
- [ ] **P1 · Crear ficha `Acenocumarol.md` (`FARM-08`)** y lote prioritario de urgencias (`Labetalol`, `Nicardipino`, `Urapidilo`, `Enalapril`, `Clopidogrel`, `Ticagrelor`, `Tiamina`)
- [ ] **P1 · Normalizar las 6 fichas del Bloque 1 (`FARM-01` a `FARM-06`)** a plantilla `CLAUDE.md` para restaurar `/dosis` e `/interaccion`
- [ ] **P1 · Reconciliar `FARM-13` (13 fármacos alto riesgo):** interacciones clave, ajuste renal/HD y reordenar `Rivaroxabán.md` / `Heparina.md`
- [ ] **P2 · Normalizar las 18 fichas con incumplimiento menor (`FARM-07`)** + duplicado `## 🔗 Relacionados` en `Insulina.md`
- [ ] **P3 · Completar fichas faltantes de `FARM-14` restantes y añadir `last_fact_checked` al resto de `20_farmacos/` (121 fichas)**

**Navegación:** [[00_Inbox/AUDITORIA_VAULT_2026-12-20/00_INDEX|Índice Auditoría 2026-12-20]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/01_Consistencia_MUST_Guardias|01 Consistencia]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/03_Fuentes_y_FactCheck|03 Fuentes]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/04_Estructura_Enlaces_Inbox|04 Estructura]]
