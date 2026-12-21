---
tags: [auditoria, mantenimiento, estructura, enlaces]
fecha: 2026-12-20
estado: pendiente de revisión
ambito: Enlaces rotos, MUST formato, residuos, solapamientos, /score y 00_Inbox
description: Auditoría estructural offline del vault publicado (enlaces rotos sin falsos positivos de tablas ni PDFs existentes, desviaciones de MUST, stubs, solapamientos, /score y triage de 00_Inbox/).
---

# 04 — Estructura, Enlaces, `/score` y Triage de `00_Inbox/`

> [!info] Reglas de análisis aplicadas
> - Los enlaces `[[Nota\|Alias]]` dentro de tablas Markdown se parsearon dividiendo por `\\?\|` (**cero falsos positivos**).
> - Los enlaces `[[...pdf]]` a PDFs **existentes** en disco (`Libros y referencias/`) se consideran **válidos** para Obsidian (**no** se marcan como problema de Quartz).

---

## 1. Enlaces rotos en el ámbito publicado (4 cubos)

| Categoría | Destinos únicos | Ocurrencias | Prioridad |
|---|---:|---:|---|
| **`EST-01` · Cat A:** nota `.md` existente bajo otro nombre / alias / mayúsculas | 7 | 11 | 🟢 P2 (fácil de reparar) |
| **`EST-02` · Cat B:** nota `.md` inexistente (backlog de fármacos/patologías o alias no detectados) | 104 | 177 | ⚪ P3 (backlog) |
| **`EST-03` · Cat C:** archivo PDF / HTML / imagen ausente en disco | 17 | 79 | 🟠 P2 (limpiar o recuperar) |
| **`EST-04` · Cat D:** referencias huérfanas / residuos | 1 | 3 | 🟢 P2 (limpiar) |
| **TOTAL** | **129** | **270** | — |

### `EST-01` · Cat A — Enlaces redirigibles a notas existentes (7 únicos, 11 ocurrencias)

| Ocurrencias | Enlace actual | Destino real existente | Archivo(s) origen |
|---:|---|---|---|
| 3× | `[[Diabetes Mellitus]]` | `Diabetes Mellitus tipo 2.md` | `20_farmacos/Insulina.md`, `Semaglutida.md` |
| 2× | `[[Artritis cristalina / Gota]]` | `Gota - Artritis Gotosa Aguda.md` (alias `Gota`) | `20_farmacos/Colchicina.md`, `Naproxeno.md` |
| 2× | `[[Estado Epiléptico]]` | `Status Epiléptico.md` (alias `estado epiléptico`) | `20_farmacos/Manitol.md`, `Midazolam.md` |
| 1× | `[[Insuficiencia cardíaca con FE reducida]]` | `Insuficiencia cardiaca.md` | `Prevención Secundaria de ASCVD.md` |
| 1× | `[[dexametasona]]` | `Dexametasona.md` | `Absceso Periamigdalino e Infecciones Cervicales Profundas.md` |
| 1× | `[[Enfermedad Inflamatoria Intestinal]]` | `Colitis Ulcerosa.md` / `Enfermedad de Crohn.md` | `20_farmacos/Azatioprina.md` |
| 1× | `[[Meningitis Bacteriana]]` | `01_Meningitis_bacteriana.md` | `20_farmacos/Manitol.md` |

### `EST-02` · Cat B — Notas `.md` inexistentes (104 únicos, 177 ocurrencias)
- **Subgrupo de fármacos faltantes** (top): `[[Labetalol]]` (8×), `[[Nicardipino]]` (7×), `[[Enalapril]]` (6×), `[[Urapidilo]]` (5×), `[[Nitroprusiato]]` (4×), `[[Hidralazina]]` (3×), `[[Clopidogrel]]` (3×), `[[Losartán]]` (3×), `[[Montelukast]]` (3×), `[[Budesónida]]` (3×), `[[Esmolol]]` (2×), `[[Ticagrelor]]` (2×), `[[Atenolol]]` (2×), `[[Quetiapina]]` (2×). *(Detalle completo en [[00_Inbox/AUDITORIA_VAULT_2026-12-20/02_Farmacos|02 Fármacos]].)*
- **Subgrupo de posibles falsos ausentes (aliases faltantes a crear en notas existentes):** `[[AAS]]` → `Aspirina.md` (2×), `[[Anafilaxia]]` → `Anafilaxia en Adultos.md` (1×), `[[Insuficiencia Renal Aguda]]` → `Fracaso Renal Agudo (FRA).md` (1×), `[[SCA - Síndrome Coronario Agudo]]` → `SCA - Evaluación Inicial y Clasificación.md` (1×), `[[HTA - Hipertensión Arterial]]` → `MOC - HTA` / notas HTA (4×), `[[RCP y Soporte Vital Avanzado]]` (4×) / `[[Parada Cardiorrespiratoria (ERC 2021)]]` (1×) → `Algoritmo de PCR Avanzada (Soporte Vital Avanzado).md`, `[[Psoriasis / Artritis Psoriásica]]` → `Psoriasis y dermatitis seborreica.md` (1×), `[[Ondansetrón]]` / `[[Idarucizumab]]` (backlog real).
- **Subgrupo de patologías/temas pendientes reales:** `[[Artritis Reumatoide]]` (4×), `[[Trastorno Bipolar]]` (4×), `[[Dolor Agudo (Manejo)]]` (4×), `[[Suero Fisiológico]]` (4×), `[[ECG]]` (4×), `[[Trasplante de órgano sólido]]` (3×), `[[Epilepsia]]` (3×), `[[Lesiones Ligamentosas]]` (2×), `[[Desfibrilador Automático Implantable]]` (2×), `[[Lupus Eritematoso Sistémico (LES)]]` (2×), `[[Intoxicación Aguda (Diagnóstico y Tratamiento)]]` (2×), `[[Anestesia y Analgesia]]` (2×), `[[Sedoanalgesia en UCI]]` (2×), `[[Litemia (Guía Terapéutica)]]` (2×), `[[Brote Lúpico / Vasculitis]]` (2×), 4 enlaces en `MOC - PSIQUIATRIA.md` (`Insomnio`, `Trastorno de personalidad`, `TCA`, `Trastornos Somatomorfos`), y enlaces menores de `20_farmacos/` y `30_Urgencias/Exploracion_Fisica/`.

### `EST-03` · Cat C — Archivos PDF / HTML / media ausentes en disco (17 únicos, 79 ocurrencias)

| Ocurrencias | Archivo ausente | Origen principal | Nota |
|---:|---|---|---|
| 50× | `Manual 12 Octubre 2022.pdf` (`27×` corto + `23×` ruta) | `01_Cardio`, `02_Neuro`, `06_Nefrologia`, `10_ORL` | Ausente en `Libros y referencias/` (ver `FNT-01`) |
| 5× | `Síncope en Urgencias - Flujograma interactivo.html` (`4×` + `1×` ruta) | `Síncope.md`, `Síncope Neurológico.md`, `Síntesis`, `Syncope-EUSEM-2024-explained.md` | HTML interactivo no presente |
| 3× | `Manual Cefaleas 2026.pdf` | 3 notas de `02_Neuro/` | Ausente (ver `FNT-01`) |
| 3× | `Manual_Urgencias_neurologicas_2023_DIGITAL.pdf` | `Vértigo en Urgencias.md`, `MUST - Mareo y Vértigo.md` | Ni siquiera figura en `00_INDEX.md` |
| 12× | 6 fotos `assets/adjuntos/Curso COT/tobillo/PXL_...jpg` (2× c/u) | `Curso COT apuntes/TOBILLO.md` | Subcarpeta `assets/adjuntos/` inexistente |
| 2× | `assets/adjuntos/Curso COT/rodilla-diagnostico-diferencial.jpg` | `Curso COT apuntes/RODILLA/RODILLA.md` | Subcarpeta `assets/adjuntos/` inexistente |
| 1× | `dibujo-anatomia-tobillo.png` | `Curso COT apuntes/TOBILLO.md` | Imagen no encontrada |
| 1× | `Meningitis_bacteriana_aguda_0.6.docx` | `01_Meningitis_bacteriana.md` | Documento Word origen no presente |
| 1× | `pag-121-img-03-lupus-discoide-cronico.jpg` | `Fotodermatosis.md` | Imagen ausente en carpeta Derma 2025 MD |
| 1× | `Gramnegativos resistentes (IDSA 2024) - Estudio interactivo.html` | `MOC - INFECCIOSAS.md` | HTML interactivo ausente |

### `EST-04` · Cat D — Referencias huérfanas / residuos (1 único, 3 ocurrencias)
- **`[[FUENTES]]`** (3×) en `10_Patologias/03_Infecciosas/Infecciones_SNC/01_Meningitis_bacteriana.md` — marcador heredado de migración (no apunta a ninguna nota real).

---

## 2. Desviaciones de formato `MUST`, residuos y notas stub

### `EST-05` · 🟠 Desviaciones de formato en `30_Urgencias/MUST/`
- **`MUST - Mareo y Vértigo.md` (único incumplimiento grave, 1/11):**
  1. Frontmatter YAML prohibido (L1–5: `fecha_revision`, `ambito`, `estado_revision`).
  2. Párrafo meta-editorial (L8) antes del enfoque clínico.
  3. **16 wikilinks `[[...]]`** en el cuerpo (L8, L50, L129, L151–154, L158, L165, L173, L206, L208, L210).
  4. **8 marcadores `**`** de negrita Markdown (L151, L153, L173).
  5. Enlaces externos Markdown `[texto](url)` (L141, L207, L209).
  6. **Bloque 7 / sección de fuentes** prohibida (L203–210).
- **`MUST - Sepsis.md` (desviación leve):** 7 bloques (en lugar de 6) y 2 wikilinks a PDF en L146.
- Los otros **9 `MUST`** cumplen estrictamente `CLAUDE.md` (`fm=False`, `#head=0`, `**=0`, `[[]]=0`, `trampas=True`, `bloques=6`).

### `EST-06` · 🟢 Residuos y archivos no-markdown en carpetas publicadas
- **`30_Urgencias/Patologia_Aguda/tmp/shots/02-mapa-seleccion.png` (247 KB):** **residuo de captura temporal** dentro de carpeta publicada públicamente en Quartz (eliminar en Fase 2).
- **3 archivos `.canvas` legítimos** en `30_Urgencias/`: `FA en Urgencias - Flujograma.canvas`, `Síncope en Urgencias - Flujograma.canvas` y `Syncope-EUSEM-2024-pathway.canvas`.
- **`CRM_2026_Revision_Aislada/`:** 6 PDFs (`fuentes/`) + 12 PNGs (`verificacion/`) publicados intencionalmente mientras dura la revisión aislada (ver solapamiento abajo).

### `EST-07` · 🟠 Notas stub / vacías publicadas en la web (`< 600 B`)
1. `10_Patologias/08_Hematologia/Síndrome Hemofagocítico.md` (**142 B, 11 líneas**): solo dice `Calcular SCORE HEMOFAGOCITICO` → **mover a `00_Inbox/`** o desarrollar.
2. `10_Patologias/14_Psiquiatria/Contención farmacologica.md` (**123 B, 7 líneas**): solo 2 fotos sin transcripción ni fuente ni `last_fact_checked` → transcribir e integrar en `Agitacion Psicomotriz en Urgencias.md` (o añadir texto).
3. `30_Urgencias/Perlas y errores.md` (**306 B, 17 líneas**): literalmente `Cuaderno pendiente de contenido` → **mover a `00_Inbox/`** hasta rellenar.
4. `90_MOCs/MOC - UROLOGIA.md` (544 B, 23 líneas): MOC corto pero legítimo (solo 4 notas en `11_Urologia/`).

---

## 3. `EST-08` · 🟢 Solapamientos temáticos entre carpetas

| Tema | Notas y carpetas implicadas | Análisis y recomendación |
|---|---|---|
| **Síncope** (5 notas, 5 carpetas) | `01_Cardio/Síncope.md`, `02_Neuro/Síncope Neurológico.md`, `30_Urgencias/MUST/MUST - Síncope.md`, `30_Urgencias/Patologia_Aguda/Síncope en Urgencias - Síntesis...md`, `30_Urgencias/Syncope-EUSEM-2024/Syncope-EUSEM-2024-explained.md` | Mayor duplicidad del vault. Mantener `01_Cardio/Síncope.md` como referencia teórica, `MUST` como guardia, `Síntesis` como puente ESC/EUSEM/NEJM y evaluar fusionar/archivar `Syncope-EUSEM-2024-explained.md`. |
| **ITU / PNA / Prostatitis** (5 notas, 2 carpetas) | `03_Infecciosas/PROA/PROA - ITU.md` vs `06_Nefrologia/{ITU-Abordaje, ITU-Situaciones Especiales, Pielonefritis Aguda, Prostatitis Aguda}.md` | Separación lógica (tabla PROA vs guía clínica), pero las notas clínicas están en `06_Nefrologia/` (no `11_Urologia/` ni `03_Infecciosas/`). Mantener URLs y sincronizar con `FACT_CHECK_2026-07-13` + `EAU 2026`. |
| **NAC** (2 notas, 2 carpetas) | `04_Neumologia/Neumonía Adquirida en la Comunidad (NAC).md` vs `04_Neumologia/NAC - Manual infecciosas.md` | Misma carpeta pero doble nota; `NAC - Manual infecciosas.md` sin `last_fact_checked`. Fusionar lo útil y retirar duplicidad tras `NAC-01..05`. |
| **Vértigo / Mareo** (4 notas, 3 carpetas) | `02_Neuro/Mareo y Vértigo - Abordaje Diagnóstico.md`, `02_Neuro/Vértigo en Urgencias.md`, `30_Urgencias/MUST/MUST - Mareo y Vértigo.md`, `30_Urgencias/Patologia_Aguda/Mareo y Vértigo - Síntesis...md` | 3 notas teóricas paralelas sin `last_fact_checked` YAML; consolidar una fuente canónica única (ver `MYV-01`/`02`). |
| **Hiperpotasemia / Hiperkaliemia** | `30_Urgencias/Ionico_AcidoBase/Hiperpotasemia.md` vs citas `[[Hiperkaliemia]]` en `00_INDEX.md` | Comprobar si se desea alias `Hiperkaliemia` en `Hiperpotasemia.md`. |
| **Meningitis / Punción Lumbar** (4 notas, 2 carpetas) | `02_Neuro/Meningitis y Encefalitis.md` + `Complicaciones de la punción lumbar.md` vs `03_Infecciosas/Infecciones_SNC/01_Meningitis_bacteriana.md` + `02_Meningitis_linfocitaria_subaguda.md` | Riesgo real de divergencia (ya ocurrido en `CONS-M02` dexametasona y `CONS-M11` TVC séptica). Designar una única fuente canónica para pautas empíricas. |
| **Agitación / Contención** (3 notas, 2 carpetas) | `14_Psiquiatria/Agitacion Psicomotriz en Urgencias.md`, `14_Psiquiatria/Contención farmacologica.md`, `MUST - Agitación Psicomotriz.md` | `Contención farmacologica.md` es solo 2 fotos; integrar en `Agitacion Psicomotriz en Urgencias.md`. |
| **CRM 2026** (3 áreas) | `CRM_2026_Revision_Aislada/` vs `01_Cardio/Síndrome Cardiorrenal.md` + `Síndrome Cardiovascular-Renal-Metabólico.md` | Integrar `CRM_2026_Revision_Aislada/` en `01_Cardio/`/`06_Nefrologia/`/`09_Endocrino/` una vez validado con `ehag098.pdf` (ESC/ERA 2026). |
| **Tétanos / Heridas** | `12_Traumatologia/Heridas y Suturas.md` vs `16_Heridas/VACUNA TETANOS.md` | Aceptable (el usuario eligió conservar `16_Heridas/` para futuras notas de heridas). |
| **Dolor Torácico / Disnea / Shock / Sepsis / Ictus / Delirium** | `10_Patologias/` ↔ `30_Urgencias/Patologia_Aguda/` ↔ `30_Urgencias/MUST/` | Arquitectura intencional en capas (teoría ↔ síntesis ↔ guardia). El reto no es fusionarlas sino mantener sincronizadas las dosis (ver `01`). |

---

## 4. `EST-09` · 🟢 Verificación de escalas clínicas (`/score`)

*(Según `CLAUDE.md`, `/score` lee la tabla de puntuación dentro de la nota y no calcula escalas no documentadas en tabla.)*

| Estado | Escalas verificadas |
|---|---|
| **✅ CON TABLA (`22`)** | `CHA2DS2-VASc/VA`, `HAS-BLED`, `Wells` *(ojo: corregir hueco 1–2, `CONS-B14`)*, `Ginebra/Geneva`, `PESI/sPESI`, `CURB-65`, `PSI/FINE`, `SOFA`, `qSOFA`, `Glasgow-Blatchford`, `Rockall`, `Oakland` *(ojo: `≤8`, `CONS-B15`)*, `Child-Pugh`, `NIHSS`, `ABCD2`, `Centor/McIsaac`, `H2FPEF`, `BISAP`, `CIWA-Ar`, `CAM/CAM-ICU`, `Ottawa`, `Canadian C-Spine/Syncope` |
| **⚠️ SOLO MENCIÓN SIN TABLA (`6`)** | **`NEWS2`** (3 menciones, recomendada por SSC 2026), **`GRACE score`** (2 menciones en SCA/`MUST - Dolor Torácico`), **`MELD`** (2 menciones), **`HFA-PEFF`** (1 mención en `Insuficiencia cardiaca.md`), **`Alvarado`** (1 mención en `MUST - Dolor Abdominal.md`), **`Ranson`** (1 mención en `Pancreatitis Aguda.md`) |
| **❌ AUSENTES (`2`)** | **`HEART score`** (dolor torácico en urgencias), **`TIMI score`** (SCA) |

*(Acción recomendada: añadir tabla Markdown para `NEWS2`, `HEART`, `GRACE`, `HFA-PEFF`, `Alvarado` y `MELD` en Fase 2/3 para habilitar `/score`.)*

---

## 5. `INB-01` · 🟠 Triage de los 6 borradores en `00_Inbox/`

| Borrador | Tamaño | Contenido resumido | Problemas / cruce con fuentes | Recomendación concreta |
|---|---:|---|---|---|
| **`ITS charla livemed.md`** | 816 B | Apuntes rápidos charla LiveMed (ITS secretor/úlcera, ureaplasma, herpes genital, mycoplasma, sífilis) | **Errores/conflictos frente a `SEIMC 2026` (`FACT_CHECK_2026-07-13/03_Infecciosas.md`):** (1) `Aciclovir 400 mg/8 h 5 días` (SEIMC 1.er episodio = **7–10 días**); (2) `Mycoplasma`: `"Tratar siempre doxiciclina 100 mg/12 h 7 días"` (SEIMC: **no cribar asintomáticos**; pauta secuencial **doxi 7 d + azitro** o **moxifloxacino** si resistencia); (3) `"Ureaplasma solo se trata en el varón"` sin matizar | **Descartar / archivar tras aplicar `ITS-01..19`** (no volcar errores a notas publicadas) |
| **`ANTIDIABÉTICOS.md`** | 129 B | 2 líneas: no combinar aGLP1 + iDPP4, intolerancia digestiva, `iSLGT2` vacío | Muy incompleto; tema cubierto en `Diabetes Mellitus tipo 2.md` (`2026-04-23`), `Semaglutida.md` e `iDPP4.md` | **Comprobar si esa perla está en `DM2.md`/`Semaglutida.md` y descartar** |
| **`Salazopirina.md`** | 104 B | `Síntomas periféricos en Espondilitis Anquilosante: 500 mg/12 h → 1 g/12 h` | Solo 3 líneas sin CIMA ni contraindicaciones (alergia sulfamidas, embarazo/fertilidad, analítica) | **Desarrollar como ficha `Sulfasalazina.md` en `20_farmacos/` desde CIMA (Fase 2)** o integrar en `Espondiloartritis` |
| **`Desescalada Biológicos.md`** | 54 B | 1 línea (`Si se realiza el riesgo de exacerbaciones es moderado`) | Demasiado vago; sin contexto ni fármaco ni fuente | **Descartar** (o confirmar con el usuario de qué patología era — ¿asma/GEMA 5.5?) |
| **`Varices.md`** | 34 B | 1 línea (`Disfunción endotelial de la vena`) | Stub vacío sin valor clínico | **Descartar** |
| **`COMO DAR MALAS NOTICIAS.md`** | 24 B | `## Protocolo **SPIKE**` (typo; es **SPIKES**) | Stub vacío | **Descartar** o desarrollar como nota de comunicación si interesa para residencia |

---

## Checkboxes de aprobación

- [ ] **`EST-01`:** corregir los 7 enlaces redirigibles (11 ocurrencias)
- [ ] **`EST-02`:** añadir aliases seguros (`AAS`, `Anafilaxia`, `IRA`, `SCA`, `PCR`) y decidir si los enlaces futuros quedan rojos en Obsidian
- [ ] **`EST-03` / `EST-04`:** limpiar `[[FUENTES]]` (×3), los 2 HTML ausentes y revisar fotos rotas de `Curso COT apuntes/` y `Fotodermatosis.md`
- [ ] **`EST-05`:** normalizar `MUST - Mareo y Vértigo.md` (y opcionalmente `MUST - Sepsis.md`) al formato texto plano de `CLAUDE.md`
- [ ] **`EST-06` / `EST-07`:** eliminar `30_Urgencias/Patologia_Aguda/tmp/shots/02-mapa-seleccion.png` y mover/resolver los 3 stubs publicados (`Síndrome Hemofagocítico`, `Contención farmacologica`, `Perlas y errores`)
- [ ] **`EST-08`:** planificar consolidación de solapamientos prioritarios (`Síncope`, `NAC`, `Vértigo`, `Meningitis`, `CRM_2026_Revision_Aislada`)
- [ ] **`EST-09`:** añadir tablas `/score` faltantes (`NEWS2`, `HEART`, `GRACE`, `HFA-PEFF`, `Alvarado`, `MELD`)
- [ ] **`INB-01`:** ejecutar triage aprobado de los 6 borradores de `00_Inbox/`

**Navegación:** [[00_Inbox/AUDITORIA_VAULT_2026-12-20/00_INDEX|Índice Auditoría 2026-12-20]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/01_Consistencia_MUST_Guardias|01 Consistencia]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/02_Farmacos|02 Fármacos]] · [[00_Inbox/AUDITORIA_VAULT_2026-12-20/03_Fuentes_y_FactCheck|03 Fuentes]]
