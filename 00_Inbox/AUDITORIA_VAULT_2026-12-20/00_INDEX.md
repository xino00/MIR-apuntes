---
tags: [auditoria, mantenimiento, indice]
fecha: 2026-12-20
estado: pendiente de revisión
ambito: Vault MIR completo (Fase 1 - solo lectura)
description: Resumen ejecutivo, dashboard de métricas y hoja de ruta P0-P3 de la auditoría profunda 360° del vault MIR (2026-12-20).
---

# Auditoría Profunda 360° del Vault MIR — Índice Ejecutivo (`2026-12-20`)

> [!warning] Estado: pendiente de revisión (Fase 1 · solo lectura)
> No se ha modificado, movido ni borrado **ningún** archivo preexistente del vault. Esta auditoría es **100 % offline/local** (sin consultas web ni CIMA externo): toda discrepancia sin fuente local verificada queda marcada explícitamente como **`requiere cotejo con Libros y referencias/ o CIMA (Fase 2)`**.

## Informes de la auditoría

- [[00_Inbox/AUDITORIA_VAULT_2026-12-20/01_Consistencia_MUST_Guardias|01 — Consistencia clínica: 11 MUST + Policlínicas (02) + Boxes (03)]] (`23 🔴 · 55 🟠 · 55 🟢 · 22 ⚪ = 155`)
- [[00_Inbox/AUDITORIA_VAULT_2026-12-20/02_Farmacos|02 — Fármacos (`20_farmacos/`, 143 fichas)]] (`8 🔴` — `FARM-03`, `05`, `06`, `08`–`12`; **nota:** `Lorazepam` y `Haloperidol` se cruzan con `01`)
- [[00_Inbox/AUDITORIA_VAULT_2026-12-20/03_Fuentes_y_FactCheck|03 — Fuentes (`Libros y referencias/`) y deuda de `last_fact_checked`]] (`8` ausentes en disco · `15+` bloques/guías sin indexar · `135` patologías sin FC)
- [[00_Inbox/AUDITORIA_VAULT_2026-12-20/04_Estructura_Enlaces_Inbox|04 — Estructura, enlaces rotos, `/score` y triage de `00_Inbox/`]] (`129` destinos rotos / `270` occ. · `6` borradores)
- **Tablero maestro Kanvas (`XMihura/Kanvas` v0.5.0 — navegador):** `kanvas.json` en la raíz del vault (`http://127.0.0.1:8765/MIR/`) · gestionado vía `python .agents/skills/kanvas/kanvas.py` (`service` con arranque automático y Tailscale).
- **Auditoría previa integrada (NO duplicada):** [[00_Inbox/FACT_CHECK_2026-07-13/INDEX|FACT_CHECK_2026-07-13]] (`43` hallazgos pendientes: `ITU-01..11`, `ITS-01..19`, `COVID-01..08`, `NAC-01..05`).

---

## Dashboard de métricas verificadas

| Dimensión | Cifra actual | Lectura rápida |
|---|---:|---|
| Notas de patología (`10_Patologias/`) | **288** | `153` con `last_fact_checked` (**53,1 %**) · `135` sin FC (`02_Neuro` 0 %, `12_Trauma` 0 %, `10_ORL` 4,8 %) |
| Fichas de fármaco (`20_farmacos/`) | **143** | `138` citan CIMA/AEMPS · solo `22` con `last_fact_checked` (**15,4 %**) · `24` fuera de plantilla (`6` graves rompen `/dosis` e `/interaccion`) · `63` mencionan CYP/interacciones · `104` ajuste renal · `47` embarazo |
| `30_Urgencias/MUST/` | **11** | `9` cumplen formato texto plano estricto · `1` incumple grave (`MUST - Mareo y Vértigo.md`) · `1` leve (`MUST - Sepsis.md`) |
| `50_Guardias/02` y `03` | **2** | `0` conflictos Git · `claritromicina 500/12 h` ya corregido en `03` · **`COLECISTITIS` duplicada** en `02` (L1608–1639 y L1641–1672) |
| Biblioteca `Libros y referencias/` | **444 archivos** | **`0` punteros Git LFS rotos** · **`0` PDFs < 15 KB** · `8` entradas de `00_INDEX.md` ausentes en disco (`Manual 12 Oct`, `GOLD 2026`, `Manual Cefaleas 2026`, `ESC 2024 PAD y Aorta`, etc.) · **`ehag098.pdf` identificado = ESC/ERA 2026 CVD+CKD** |
| Enlaces rotos (ámbito publicado, sin falsos positivos de `\|` ni PDFs en disco) | **129 únicos / 270 occ.** | Cat A redirigibles: `7` (`11` occ.) · Cat B notas inexistentes: `104` (`177` occ.) · Cat C PDF/HTML/media ausentes: `17` (`79` occ.) · Cat D residuos (`[[FUENTES]]`): `1` (`3` occ.) |
| Escalas clínicas (`/score`) | **30 evaluadas** | `22` con tabla · `6` solo mención sin tabla (`NEWS2`, `GRACE`, `MELD`, `HFA-PEFF`, `Alvarado`, `Ranson`) · `2` ausentes (`HEART`, `TIMI`) |
| `00_Inbox/` borradores pendientes | **6 archivos** | `ITS charla livemed.md` contiene errores frente a SEIMC 2026 · `4` stubs/incompletos · `1` (`Salazopirina.md`) candidato a ficha `Sulfasalazina.md` |

---

## Top 10 riesgos críticos de seguridad clínica (`P0`)

1. **`FACT_CHECK_2026-07-13/` (43 hallazgos):** sotrovimab retirado, remdesivir `<30 mL/min`, interacciones Paxlovid, urosepsis gentamicina, gonococia/herpes/tricomonas/neurosífilis/PEP embarazo, NAC (`ITU-01..11`, `ITS-01..19`, `COVID-01..08`, `NAC-01..05`).
2. **`Lorazepam 1-40 mg IM` (errata ×10):** propagado en **3 notas** (`20_farmacos/Lorazepam.md` L46, `MUST - Agitación Psicomotriz.md` L148, `Delirium Tremens` L127) (`CONS-M01` / `FARM-05`).
3. **`Haloperidol máx. 100 mg/24 h` VO/SC/IV:** propagado en **3 notas** (`20_farmacos/Haloperidol.md` L37–39, `MUST - Agitación` L121, `Agitacion Psicomotriz` L89) (`FARM-03`).
4. **`Vitamina D 400-800 mg/d` (×1.000):** en `03` (L657, L748) y heredado en `Colitis Ulcerosa.md` (L67, L111, L173, L221) (`CONS-B02`).
5. **`Urea 30mg/d o 15mg/12h` (×1.000)** (`03` L1170, `CONS-B03`) y **glucosa basal `100-150mg` (×1.000)** (`03` L53, `CONS-B06`).
6. **`Actocortina 0.5mg/kg IV` en EPOC (infradosis 4×)** (`03` L106, `CONS-B01`) y **`Pancreatitis 5-10 mL/kg/h` 12–24 h** (`MUST - Dolor Abdominal` L155/L230, `CONS-M05`).
7. **Desigualdades/signos invertidos:** **`Cr <1 mg/dL`** en profilaxis SHR (`03` L932 + `Complicaciones de la Cirrosis Hepática.md` L78/L148, `CONS-B04`), **`Proteínas <1 g/dL`** en Runyon PBS (`03` L941, `CONS-B05`), **`mediación hipoglucemiante`** (`03` L1252, `CONS-B07`), **`NaCO3`** + contradicción Resincalcio (`03` L1233–1238, `CONS-B08`).
8. **Errores de principio activo/unidad/interacción en `02`:** **`ENEMA CASEN 250mg`** (`02` L1702 + `Estreñimiento Agudo.md` L29/L66, `CONS-P01`), **`Oximetazolina (Rhinospray®)`** (es tramazolina máx. 3 d, `CONS-P02`), **`250cl` alcohol** (`CONS-P03`), **brivudina ±4 sem / valaciclovir renal** (`CONS-P04`), **naproxeno `775mg`** (`CONS-P05`), **`octeótrido 100 mg`** (`CONS-P06`).
9. **Discrepancias farmacológicas/soporte vital:** **`Adrenalina` 10×** (`Adrenalina.md` L40 vs `Shock.md` L51, `FARM-09`), **`Adrenalina 30-100 ml/h`** (`MUST - Disnea` L189, `CONS-M04`), **`Valproato 15 vs 40 mg/kg IV`** (`FARM-11`), **`Noradrenalina` solo CVC** (`FARM-10`), **`Quelantes` sorbitol en Patiromer** (`FARM-06`), **`Nitroglicerina 0.25-0.5 mg/h`** (`FARM-12`), **`Ceftriaxona + Ringer Lactato`** (`CONS-M06`/`M31`).
10. **Seguridad infecciosa inmediata:** **tacto rectal en neutropenia febril** (`MUST - Fiebre` L69 + `MUST - Sepsis` L54, `CONS-M07`/`M08`), **doble betalactámico en Código Sepsis** (`03` L1401, `CONS-B09`), **`amoxi/clav 875/125`** en EPOC (`MUST - Disnea` L150 + `MUST - Fiebre` L140, `CONS-M03`/`M24`), **dexametasona en MBA** (`0,15 mg/kg` vs `10 mg`, `CONS-M02`).

---

## Matriz maestra de ejecución por oleadas (`P0` → `P3`)

| Oleada | Objetivo | Bloques incluidos | Fuentes necesarias en Fase 2 |
|---|---|---|---|
| **`P0` · Inmediata** | Seguridad clínica y errores ×10 / ×1.000 / signos invertidos | `FACT_CHECK_2026-07-13/` (`43`) + `CONS` críticos (`23` + bugs heredados en `Colitis Ulcerosa`, `Cirrosis`, `Estreñimiento`) + `FARM` críticos (`FARM-03`, `05`, `06`, `08`–`12` + `Shock.md`) | CIMA/AEMPS online + `Libros y referencias/` locales |
| **`P1` · Corto plazo** | Consistencia de guardia y herramientas `/dosis` e `/interaccion` | `CONS` altos (`55`) + normalizar las `6` fichas `FARM-01..06` + completar interacciones/renal/HD en `FARM-13` + crear **`Acenocumarol.md`** y lote crítico de fármacos ausentes (`Labetalol`, `Nicardipino`, `Urapidilo`, `Enalapril`, `Clopidogrel`, `Ticagrelor`, `Tiamina`) + eliminar duplicado `COLECISTITIS` en `02` | CIMA/AEMPS + `PROA FJD` + `SEPSIS 2026.pdf` + `Manual 12 Oct` / `Manual Cefaleas 2026` (si se recuperan) |
| **`P2` · Medio plazo** | Guías 2026 ya en disco + higiene estructural | Volcar **`ESC 2026 IC`**, **`ESC-ERA 2026 (ehag098.pdf)`**, **`EAU 2026`**, **`KDIGO 2026 AKI`**, **`ADA 2026`**, **`ORL 2026`**, **`UpToDate C. difficile`** · sincronizar `Libros y referencias/00_INDEX.md` (mover/renombrar `ehag098.pdf`) · `EST-01`, `EST-03`, `EST-04` (`[[FUENTES]]`), `EST-05` (`MUST - Mareo y Vértigo`), `EST-06` (borrar `tmp/shots/02-mapa-seleccion.png`), `EST-07` (3 stubs publicados), `FARM-07` (18 fichas menores + `Rivaroxabán`/`Heparina` 1↔5) | Guías ya presentes en disco |
| **`P3` · Largo plazo** | Backlog completo y consolidación | Oleadas 2 y 3 de las `135` patologías sin `last_fact_checked` (`02_Neuro` 26, `12_Trauma` 30, `04_Neumo` 9, `14_Psiquiatria` 6, etc.) · `121` fichas restantes de `20_farmacos/` · `EST-08` (solapamientos `Síncope`/`NAC`/`Vértigo`/`Meningitis`/`CRM_2026`) · `EST-09` (tablas `/score`: `NEWS2`, `HEART`, `GRACE`, `HFA-PEFF`, `Alvarado`, `MELD`) · `INB-01` (triage de los 6 borradores) | Recuperación PDFs faltantes (`FNT-01`) + guías sociedades |

---

## Decisiones solicitadas para iniciar Fase 2

Marcar qué bloques apruebas ejecutar primero (por ejemplo, empezar por `P0` con cotejo CIMA online y aplicar bloque a bloque):

- [ ] **Aprobar `P0-A`:** aplicar los 43 hallazgos de [[00_Inbox/FACT_CHECK_2026-07-13/INDEX|FACT_CHECK_2026-07-13]] (`ITU`, `ITS`, `COVID-19`, `NAC`)
- [x] **Aprobar `P0-B`:** corregir los `23` hallazgos `🔴 Crítico` de `01_Consistencia_MUST_Guardias.md` + bugs heredados en `10_Patologias/` (con cotejo CIMA donde proceda)
- [x] **Aprobar `P0-C`:** corregir los `8` hallazgos `🔴 Crítico` de `02_Farmacos.md` (incluyendo `Lorazepam`, `Haloperidol`, `Quelantes`, `Adrenalina`/`Shock`, `Noradrenalina`, `Valproato`, `Nitroglicerina`) y crear `Acenocumarol.md`
- [ ] **Aprobar `P1`:** normalizar `FARM-01..06`, reconciliar `FARM-13`, resolver `55` hallazgos `🟠 Alto` de `01` y eliminar duplicado `COLECISTITIS`
- [ ] **Aprobar `P2`:** higiene rápida (`tmp/shots/`, `[[FUENTES]]`, `EST-01`, `MUST - Mareo y Vértigo`, `ehag098.pdf`, `00_INDEX.md`) + volcado de guías 2026 en disco
- [ ] **Aprobar `P3`:** triage de los 6 borradores (`INB-01`), tablas `/score` (`EST-09`), solapamientos (`EST-08`) y oleadas de las `135` patologías sin `last_fact_checked`
