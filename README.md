# BNCC Habilidades — Dataset

Structured JSON dataset containing all **1,617 habilidades (skills)** from the Brazilian **Base Nacional Comum Curricular (BNCC)** for Ensino Fundamental and Ensino Médio.

---

## Source

| | |
|---|---|
| **Origin** | Ministério da Educação (MEC) — BNCC |
| **Official download site** | [downloadbncc.mec.gov.br](https://downloadbncc.mec.gov.br) |
| **Date extracted** | March 2026 |

---

## File

| | |
|---|---|
| **Filename** | `bncc_habilidades.json` |
| **Size** | ~787 KB |
| **Encoding** | UTF-8 |
| **Format** | JSON array of objects |
| **Total records** | 1,617 |

---

## Schema

Each object in the array represents a single BNCC habilidade:

```json
{
  "code": "EF09MA09",
  "etapa": "Ensino Fundamental",
  "componente": "Matemática",
  "ano": "9º",
  "unidade_tematica": "Álgebra",
  "objeto_conhecimento": "Expressões algébricas",
  "descricao": "Compreender os processos de fatoração de expressões algébricas, com base em suas relações com os produtos notáveis"
}
```

### Field reference

| Field | Type | Description | Example |
|---|---|---|---|
| `code` | `string` | Unique BNCC alphanumeric code | `"EF09MA09"`, `"EM13LGG201"` |
| `etapa` | `string` | Education stage | `"Ensino Fundamental"` or `"Ensino Médio"` |
| `componente` | `string` | Curricular component (subject/area) | `"Matemática"`, `"Língua Portuguesa"` |
| `ano` | `string` | Grade/year(s) the skill applies to | `"9º"`, `"1º, 2º, 3º"` |
| `unidade_tematica` | `string` | Thematic unit (EF only, empty for EM) | `"Álgebra"`, `"Geometria"` |
| `objeto_conhecimento` | `string` | Knowledge object (EF only, empty for EM) | `"Expressões algébricas"` |
| `descricao` | `string` | Full description of the skill | Human-readable PT-BR text |

---

## Code format

BNCC skill codes follow a specific naming convention:

### Ensino Fundamental

```
EF 09 MA 09
│  │  │  └── Skill number (sequential within the year/component)
│  │  └───── Component: LP, MA, CI, GE, HI, AR, EF, LI, ER, CO
│  └──────── Year: 01–09
└─────────── Stage: EF = Ensino Fundamental
```

**Component abbreviations:**

| Code | Component |
|---|---|
| `LP` | Língua Portuguesa |
| `MA` | Matemática |
| `CI` | Ciências |
| `GE` | Geografia |
| `HI` | História |
| `AR` | Arte |
| `EF` | Educação Física |
| `LI` | Língua Inglesa |
| `ER` | Ensino Religioso |
| `CO` | Computação |

### Ensino Médio

```
EM 13 LGG 201
│  │  │   └── Competency (first digit) + Skill number (remaining digits)
│  │  └────── Area: LGG, MAT, CNT, CHS, LP, CO
│  └───────── Year range: 13 = 1º ao 3º ano
└──────────── Stage: EM = Ensino Médio
```

**Area abbreviations:**

| Code | Area |
|---|---|
| `LGG` | Linguagens e suas Tecnologias |
| `MAT` | Matemática e suas Tecnologias |
| `CNT` | Ciências da Natureza e suas Tecnologias |
| `CHS` | Ciências Humanas e Sociais Aplicadas |
| `LP` | Língua Portuguesa (Ensino Médio) |
| `CO` | Computação (Ensino Médio) |

---

## Statistics

### By stage

| Stage | Skills |
|---|---|
| Ensino Fundamental | 1,408 |
| Ensino Médio | 209 |
| **Total** | **1,617** |

### Ensino Fundamental — by component

| Component | Skills |
|---|---|
| Língua Portuguesa | 391 |
| Matemática | 247 |
| História | 151 |
| Geografia | 123 |
| Ciências | 111 |
| Computação | 104 |
| Língua Inglesa | 88 |
| Educação Física | 69 |
| Ensino Religioso | 63 |
| Arte | 61 |

### Ensino Médio — by area

| Area | Skills |
|---|---|
| Língua Portuguesa (EM) | 54 |
| Matemática e suas Tecnologias | 43 |
| Ciências Humanas e Sociais Aplicadas | 32 |
| Linguagens e suas Tecnologias | 28 |
| Computação (EM) | 26 |
| Ciências da Natureza e suas Tecnologias | 26 |

---

## License

This data is published by the Brazilian Ministry of Education (MEC) as a public normative document. The BNCC is referenced by federal law (LDB, Lei nº 9.394/1996) and is freely available for educational use.
