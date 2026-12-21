---
tags: [auditoria, mantenimiento, referencia, factcheck]
fecha: 2026-12-20
estado: pendiente de revisión
ambito: Libros y referencias + 10_Patologias (135 notas sin last_fact_checked)
description: Mapa de trazabilidad entre el disco real de Libros y referencias/ y 00_INDEX.md, guías 2025-2026 sin volcar y backlog priorizado de las 135 patologías sin last_fact_checked.
---

# 03 — Fuentes (`Libros y referencias/`) y Deuda de Fact-Check

> [!info] Salud física de la biblioteca
> - **444 archivos reales** en `Libros y referencias/` (incluyendo `67` PDFs en `12_Rehabilitacion/Ejercicios_SERMEF/` y `261` archivos en `Actualizacion-Recopilacion-Dermatologia-2025-Markdown/`).
> - **0 punteros Git LFS sin descargar** y **0 PDFs < 15 KB**: todos los archivos presentes en disco están físicamente íntegros.
> - **Regla acordada:** los enlaces `[[...pdf]]` a PDFs existentes en disco se consideran **válidos** para Obsidian (no se marcan como problema de Quartz).

---

## 1. Desajustes entre `Libros y referencias/00_INDEX.md` y el disco real

### `FNT-01` · 🟠 Archivos listados en `00_INDEX.md` pero **AUSENTES en disco** (8 archivos)

| Archivo en `00_INDEX.md` | Línea índice | Impacto real en el vault | Acción recomendada (Fase 2) |
|---|---:|---|---|
| `01_General/Manual 12 Octubre 2022.pdf` | L16, L23, L35 | **Alto:** fuente fallback transversal; citado en **50 wikilinks** (`27×` corto + `23×` ruta completa) en notas publicadas | Recuperar el PDF desde copia local/LFS o documentar su ausencia |
| `02_Cardiologia/ESC 2024 - PAD y Aorta.pdf` | L59 | **Medio-Alto:** valida `Síndrome Aórtico Agudo y Enfermedad Aórtica.md` (`last_fact_checked: 2026-04-20`) | Recuperar PDF |
| `04_Neumologia/GOLD 2026.pdf` | L81 | **Medio-Alto:** valida `EPOC` estable y exacerbaciones (`2026-05-19`) | Recuperar PDF |
| `05_Infecciosas/Mandell,-Douglas,-and-Bennetts-Principles-and-Practice-of-Infectious-Diseases-2-Volume-Set.pdf` | L96 | **Medio:** tratado general de consulta de infecciosas | Recuperar PDF o retirar de `00_INDEX.md` |
| `06_Neurologia/Manual Cefaleas 2026.pdf` | L109 | **Alto:** bloquea cierre de `CONS-M12`, `CONS-M13` y `CEF-06` (cefaleas/migraña) | Recuperar PDF (citado en 3 notas) |
| `09_Urgencias_FJD/Atencion de la Hematuria.doc` | L143 | **Bajo:** segunda fuente (sigue presente `PROTOCOLO HEMATURIA.pdf`) | Recuperar o archivar referencia |
| `09_Urgencias_FJD/Atencion RAO Urgencias.doc` | L144 | **Medio:** única fuente local dedicada de `RAO` | Recuperar o conseguir versión PDF |
| `09_Urgencias_FJD/CODIGO SEPSIS.docx` | L145 | **Medio-Alto:** activación institucional FJD (sigue presente `SEPSIS 2026.pdf`) | Recuperar o actualizar con protocolo FJD vigente |

*(Nota: `Sustancias.pdf` no falta; era un fragmento de `GPC Trastorno Mental Grave + Sustancias.pdf`, que sí está en `08_Psiquiatria/`.)*

### `FNT-02` · 🟢 Carpetas renombradas / ubicaciones desfasadas en `00_INDEX.md`
- `03_Nefrologia/` en `00_INDEX.md` ahora se llama **`03_Nefrologia_Urologia/`** en disco (y contiene también guías EAU 2026 de Urología).
- `ATS 2025 - NAC adultos - snapshot HTML 2026-07-13.md` aparece listado bajo `04_Neumologia/` en `00_INDEX.md`, pero en disco está en **`05_Infecciosas/`**.
- `ESC 2021 - Insuficiencia Cardiaca.pdf` y `ESC 2023 - IC Focused Update.pdf` están **duplicados** en `01_General/Sindrome_Cardiorrenal_Metabolico/` y en `02_Cardiologia/` (y ya existe `ESC 2026 - Insuficiencia Cardiaca.pdf`).

### `FNT-03` · 🟠 Archivos **presentes en disco NO indexados** en `00_INDEX.md`

| Ubicación real en disco | Tamaño | Qué es / notas que afecta |
|---|---:|---|
| **`ehag098.pdf`** (en raíz de `Libros y referencias/`) | 7.475 KB | **Identificado:** **`2026 ESC Guidelines for the management of cardiovascular disease and chronic kidney disease (in collaboration with ERA)`**, *Eur Heart J (2026) 00, 1–102*, doi:`10.1093/eurheartj/ehag098` (descargado 01/10/2026). Renombrar a `ESC-ERA 2026 - ECV y ERC.pdf` y mover a `02_Cardiologia/` o `03_Nefrologia_Urologia/`. |
| `01_General/sincope_NEJMcp2517255.pdf` | 560 KB | Revisión clínica NEJM sobre Síncope |
| `01_General/Sindrome_Cardiorrenal_Metabolico/Actualización para el tratamiento de la DM2... (2025)6.pdf` | 5.836 KB | Guía SEMI/Grupo DM, Obesidad y Nutrición 2025 |
| `01_General/Sindrome_Cardiorrenal_Metabolico/DelphiCRM_interactivo_completo.pdf` | 632 KB | Consenso Delphi CRM |
| `01_General/Sindrome_Cardiorrenal_Metabolico/cuadriptico_insuficiencia_cardiaca.pdf` + `Guias_de_Referencia.md` | 3.226 KB | Material resumen IC/CRM |
| `02_Cardiologia/ndumele-et-al-2026-2026-aha-acc-ada-asn-guideline...pdf` + `CKM 2026 - AHA-ACC-ADA-ASN.md` | 6.743 KB | Guía CKM 2026 AHA/ACC/ADA/ASN (sí se cita en `Síndrome Cardiovascular-Renal-Metabólico.md`) |
| `02_Cardiologia/ACC-AHA 2026 - Dislipemia/` (2 PDFs) | 7.545 KB | Partes 1 y 2 no listadas como archivos individuales |
| `02_Cardiologia/GPC_ESC_2024_sindromes-cononarios-crónicos.pdf` + `GPC_ESC_2024_SCC.md` | 5.113 KB | Guía ESC 2024 SCC (typo `cononarios` en nombre) |
| **`03_Nefrologia_Urologia/EAU-Guidelines-on-Urolithiasis-2026.pdf`** | 1.066 KB | **EAU 2026 Urolitiasis** (`Cólico Renoureteral.md`) |
| **`03_Nefrologia_Urologia/EAU-Guidelines-on-Urological-Infections-2026_...pdf`** | 1.070 KB | **EAU 2026 Infecciones urológicas** (`ITU`, `PNA`, `Prostatitis`, `Orquiepididimitis`) |
| **`03_Nefrologia_Urologia/KDIGO-2026-AKI-AKD-Guideline-Public-Review-Draft-March-2026.pdf`** | 5.984 KB | **KDIGO 2026 AKI/AKD (borrador revisión pública)** (`Fracaso Renal Agudo (FRA).md`) |
| `05_Infecciosas/Clostridioides difficile infection in adults... - UpToDate.pdf` + `guia_clinica_clostridioides_difficile_adultos.md` | 1.320 KB | UpToDate *C. difficile* |
| `05_Infecciosas/IDSA 2025 - Faringitis estreptococica parte 1 - suplemento.pdf` | 1.027 KB | Suplemento de la parte 1 |
| `05_Infecciosas/IDSA 2025 - COVID-19/` (5 archivos) y `IDSA 2025 - ITU complicada/` (8 archivos) | — | Carpetas citadas globalmente, archivos individuales no desglosados |
| `06_Neurologia/approach-to-the-history-and-evaluation-of-vertigo-and.{pdf,md}` | 291 KB | Artículo Fife (Continuum) sobre vértigo/mareo |
| **`09_Urgencias_FJD/ORL/2026/` (12 PDFs)** | ~980 KB | **12 algoritmos FJD ORL 2026** (derivación, absceso/postamigdalectomía, cuerpo extraño, epistaxis, hipoacusia, otalgia, parálisis facial, otológica traumática, sd vestibular, traumatismo nasal, tumefacción glandular, alergia betalactámicos) |

---

## 2. `FNT-04` · 🟠 Guías 2025–2026 en disco **sin volcar o sin validar** en `10_Patologias/`

| Guía en disco | Notas objetivo | `last_fact_checked` actual | Estado de volcado |
|---|---|---|---|
| **`02_Cardiologia/ESC 2026 - Insuficiencia Cardiaca.pdf`** | `Insuficiencia cardiaca.md`, `ICA.md`, `Manejo Diurético...md`, `Síndrome Cardiorrenal.md` | `2026-04-20` / `2026-04-23` (**basadas aún en ESC 2021/2023**) | **Pendiente de volcar (P2)** |
| **`ehag098.pdf` (ESC/ERA 2026 CVD+CKD)** | `ERC - Manejo de Comorbilidades`, `ERC - Prevención`, `MOC - CRM 2026`, `Síndrome CRM` | `NONE` en las 2 ERC; `2026-06-20` (AHA/ACC) en CRM | **Pendiente de volcar (P2)** |
| **`03_Nefrologia_Urologia/EAU-Guidelines-on-Urolithiasis-2026.pdf`** | `Cólico Renoureteral.md` | `NONE` | **Pendiente de volcar (P2)** |
| **`03_Nefrologia_Urologia/EAU-Guidelines-on-Urological-Infections-2026...pdf`** | `Escroto Agudo y Orquiepididimitis.md` (`ITU`/`PNA`/`Prostatitis` ya `2026-09-20`, pero sin `fuente:` YAML) | `NONE` (Orquiepid.); `2026-09-20` (otras 3) | **Pendiente en Orquiepididimitis + añadir `fuente:` (P2)** |
| **`03_Nefrologia_Urologia/KDIGO-2026-AKI-AKD-Guideline-Public-Review-Draft...pdf`** | `Fracaso Renal Agudo (FRA).md` | `NONE` | **Borrador; revisar y etiquetar como draft (P2)** |
| **`11_Endocrino/standards-of-care-2026.pdf` (ADA 2026)** | `Hiperglucemia Simple.md` (`DM2` `2026-04-23`, `CAD`/`SHH` `2026-06-09` sin `fuente:`) | `NONE` (Hiperglucemia) | **Pendiente en `Hiperglucemia Simple.md` (P2)** |
| **`09_Urgencias_FJD/ORL/2026/` (12 PDFs)** | 20/21 notas de `10_ORL/` (tienen `fecha_revision: 2026-09-29`, pero **sin `last_fact_checked`**) | `NONE` (20/21 notas) | **Formalizar `last_fact_checked` y sincronizar `02` (P2)** |
| `05_Infecciosas/Clostridioides difficile... - UpToDate.pdf` | `PROA - Infecciones Gastrointestinales.md` | `NONE` | **Pendiente de volcar (P2)** |
| `05_Infecciosas/AASLD-IDSA 2025 - Hepatitis B cronica.pdf` | `Hepatitis Virales (A-E).md` | `2026-06-24` (sin `fuente:` YAML) | Verificar y completar `fuente:` (P3) |
| `05_Infecciosas/IDSA 2025 - Faringitis estreptococica parte 1.pdf` | `Faringoamigdalitis Aguda.md` | `2026-06-09` (sin `fuente:` YAML) | Verificar parte 1 + completar `fuente:` (P3) |
| `05_Infecciosas/SEIMC-SEMTSI 2024 - Enfermedades febriles importadas.pdf` | `Enfermedades del Viajero - Aproximación Práctica.md` | `2026-06-24` (sin `fuente:` YAML) | Completar `fuente:` (P3) |
| `06_Neurologia/approach-to-the-history-and-evaluation-of-vertigo-and.pdf` | `Mareo y Vértigo - Abordaje Diagnóstico.md`, `Vértigo en Urgencias.md` | `NONE` | Formalizar `last_fact_checked` (P2) |
| `01_General/sincope_NEJMcp2517255.pdf` | `Síncope.md` (`2026-05-20`), `Síntesis` (`2026-10-30`) | `2026-05-20` / `2026-10-30` | Verificar si `Síncope.md` incorpora la revisión NEJM (P3) |

*(Ya volcadas y con `last_fact_checked`: `ACC-AHA 2026 Dislipemia`, `GPC ESC 2024 SCC`, `AHA-ACC-ADA-ASN 2026 CKM` en `Síndrome CRM`, `DM2` con ADA 2026.)*

---

## 3. `FNT-05` · Backlog priorizado de las **135 / 288 notas** de `10_Patologias/` sin `last_fact_checked`

### Desglose por especialidad

| Especialidad | Total | Con `last_fact_checked` | Sin `last_fact_checked` | % auditado | PDF dedicado en disco |
|---|---:|---:|---:|---:|---|
| `01_Cardio` | 51 | 51 | 0 | 100,0 % | Sí (salvo `ESC 2024 PAD y Aorta` ausente) |
| `07_Reumatologia` | 10 | 10 | 0 | 100,0 % | No (fallback Manual) |
| `13_Dermatologia` | 34 | 31 | 3 | 91,2 % | Sí (carpeta Derma 2025 MD) |
| `09_Endocrino` | 5 | 4 | 1 | 80,0 % | Sí (`ADA 2026`) |
| `05_Digestivo` | 24 | 19 | 5 | 79,2 % | Parcial (`10_Digestivo/`, falta EII/pancreatitis) |
| `06_Nefrologia` | 9 | 6 | 3 | 66,7 % | Sí (`KDIGO 2024/2026`, `EAU 2026`, `ehag098.pdf`) |
| `08_Hematologia` | 9 | 5 | 4 | 55,6 % | Parcial (anemias UpToDate) |
| `04_Neumologia` | 20 | 11 | 9 | 55,0 % | Parcial (`GEMA 5.5`, falta `GOLD 2026`) |
| `03_Infecciosas` | 35 | 12 | 23 | 34,3 % | Sí (`SEPSIS 2026`, `PROA`, `IDSA`, `SEIMC`) |
| `11_Urologia` | 4 | 1 | 3 | 25,0 % | Sí (`EAU 2026`, `HEMATURIA FJD`, falta `RAO.doc`) |
| `14_Psiquiatria` | 8 | 2 | 6 | 25,0 % | Parcial (AUD/Withdrawal/TMG) |
| `10_ORL` | 21 | 1 | 20 | 4,8 % | Sí (`ORL/2026/` 12 PDFs) |
| `02_Neuro` | 26 | 0 | **26** | **0,0 %** | Muy escaso (falta `Manual Cefaleas 2026.pdf`) |
| `12_Traumatologia` | 30 | 0 | **30** | **0,0 %** | Parcial (`POLITRAUMA FJD` + `SERMEF`) |
| `15_Ginecologia` | 1 | 0 | 1 | 0,0 % | No |
| `16_Heridas` | 1 | 0 | 1 | 0,0 % | No |
| **TOTAL** | **288** | **153** | **135** | **53,1 %** | — |

### Organización en 3 oleadas de trabajo

- **Oleada 1 (P1/P2 — Alto riesgo clínico + PDF ya en disco, 41 notas):**
  - `03_Infecciosas/Sepsis/` (5 notas) → **`SEPSIS 2026.pdf`** + **`Evans 2021`**.
  - `03_Infecciosas/PROA/` (9 notas) → **`PROA Antibioticos vs 23 abril.pdf`**, **`PROA FJD.pdf`**, **`IDSA 2025 ITU`**, **`SEIMC 2026 ITS`**, **`UpToDate C. difficile`**. *(Nota: priorizar junto con `FACT_CHECK_2026-07-13/`.)*
  - `06_Nefrologia/` (3 notas: `ERC - Manejo de Comorbilidades`, `ERC - Prevención`, `FRA`) → **`ehag098.pdf`**, **`KDIGO 2024`**, **`KDIGO 2026 AKI draft`**.
  - `11_Urologia/` (3 notas: `Cólico Renoureteral`, `Escroto Agudo`, `RAO`) → **`EAU 2026 Urolitiasis/ITU`**.
  - `09_Endocrino/` (1 nota: `Hiperglucemia Simple.md`) → **`ADA 2026`**.
  - `10_ORL/` (20 notas) → **`09_Urgencias_FJD/ORL/2026/`** (ya revisadas en septiembre 2026, falta cerrar y etiquetar `last_fact_checked`).

- **Oleada 2 (P2/P3 — Alto riesgo clínico, requieren recuperar PDFs faltantes o cotejo externo, 56 notas):**
  - `02_Neuro/` (**26 notas**, 0 % auditado — máxima prioridad tras Oleada 1: `Ictus`, `HIC`, `HSA`, `Status Epiléptico`, `Meningitis`, `HTIC`, `Coma`, `TCE`, `TVC`, `Mielopatías`, `Crisis Miasténica`, `GBS`, `SNM`, `Cefaleas` ×5, `Vértigo` ×2, `SCA`, etc.).
  - `03_Infecciosas/Infecciones_SNC/` (7 notas) + `Perfusión Extendida` + `Gripe` (9 notas).
  - `04_Neumologia/` (9 notas: `EPOC reagudizado`, `IRA`, `SDRA`, `NAC - Manual infecciosas`, `Asma` ×3, `Broncoespasmo en IRVA`, `Rinitis`).
  - `05_Digestivo/Dolor_Abdominal/` (5 notas).
  - `14_Psiquiatria/` (6 notas: `Delirium Tremens` —urgente por `Lorazepam 1-40 mg IM`—, `Contención farmacologica`, `Intento Autolitico`, `Psicosis Aguda`, `TDM`, `Ansiedad`).
  - `08_Hematologia/` (4 notas: `Anemia Ferropénica`, `Anemia Macrocítica`, `Pancitopenia`, `Síndrome Hemofagocítico` [stub]).

- **Oleada 3 (P3 — Menor urgencia vital o especialidades estables, 35 notas):**
  - `12_Traumatologia/` (30 notas: 15 generales + 12 `Curso COT apuntes/` + 3 `Ejercicios_SERMEF/`).
  - `13_Dermatologia/` (3 notas sin FC: `VIRUS.md`, `Dermatología pediátrica.md`, `Lesiones cutáneas en el paciente oncohematológico.md`).
  - `15_Ginecologia/Anticoncepción Hormonal - Guía Clínica.md` (1 nota).
  - `16_Heridas/VACUNA TETANOS.md` (1 nota).

---

## Checkboxes de aprobación

- [ ] **`FNT-01`:** recuperar los 8 archivos ausentes de `Libros y referencias/` (prioridad: `Manual 12 Octubre 2022.pdf`, `Manual Cefaleas 2026.pdf`, `GOLD 2026.pdf`, `ESC 2024 - PAD y Aorta.pdf`, `CODIGO SEPSIS.docx`)
- [ ] **`FNT-02` / `FNT-03`:** renombrar y reubicar `ehag098.pdf` (`ESC-ERA 2026 - ECV y ERC.pdf`), corregir typo `cononarios`, eliminar duplicados de `ESC 2021/2023` en `01_General/` y sincronizar `Libros y referencias/00_INDEX.md`
- [ ] **`FNT-04`:** planificar volcado de guías 2026 en disco (`ESC 2026 IC`, `ESC-ERA 2026 ehag098`, `EAU 2026`, `KDIGO 2026 AKI`, `ADA 2026`, `ORL 2026`)
- [ ] **`FNT-05`:** aprobar ejecución por oleadas de las 135 patologías sin `last_fact_checked` (Oleada 1 → Oleada 2 → Oleada 3)

**Navegación:** [[00_Inbox/AUDITORIA_VAULT_2026-12-20/00_INDEX|Índice Auditoría 2026-12-20]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/01_Consistencia_MUST_Guardias|01 Consistencia]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/02_Farmacos|02 Fármacos]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/04_Estructura_Enlaces_Inbox|04 Estructura]]
