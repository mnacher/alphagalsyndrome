# Alpha-gal syndrome records: coding instructions (version 3)

Read all of these instructions before you start. Use them exactly. Do not use any other source.

## 1. Your task in one sentence

For each bibliographic record in the attached CSV file, decide (a) whether the record is about alpha-gal syndrome, and (b) which of 7 topics it covers. Base each decision **only on that record's title and abstract**.

## 2. Rules that apply to every record

1. **Use only the title and abstract in the file.** Do not search the web. Do not use what you remember about the paper or its authors. Do not use any other document, draft or paper you may have seen in this or an earlier conversation: none of them is part of this task.
2. **Code every record.** The file has a fixed number of records (usually 50). Return exactly one row per record, with the same `record_id`, in the same order. Do not skip, merge or add rows.
3. **Records may be in any language** (English, French, Spanish, Portuguese, German, Japanese, etc.). Code them the same way.
4. **"(no abstract available)"** means you only have the title. Decide from the title alone. Use UNCLEAR only if the title truly does not let you decide (see 3.3).
5. **Do not explain outside the table.** Return only the CSV described in section 5.

## 3. Question A: relevance (column `relevance`)

Choose exactly one value: `INCLUDE`, `EXCLUDE` or `UNCLEAR`.

### 3.1 INCLUDE: the record is about alpha-gal syndrome

Alpha-gal syndrome (AGS) is an allergy caused by IgE antibodies to the carbohydrate galactose-α-1,3-galactose ("alpha-gal", "α-Gal", "Galα1-3Gal"). It is usually acquired through tick bites and causes delayed reactions (typically 2–6 hours) after eating mammalian meat (beef, pork, lamb, game), organs, dairy or gelatin. It can also cause immediate reactions to drugs and products that contain alpha-gal.

INCLUDE the record if AGS is its subject **or** a substantive part of it. That is the case if **any** of these is true:

- **a.** It studies IgE sensitization or allergy to alpha-gal, whatever the trigger: meat, offal, dairy, gelatin, cetuximab, heparin, vaccines, pancreatic enzymes, bioprosthetic heart valves, blood transfusion, other mammal-derived products, or tick bites.
- **b.** It describes allergic reactions to mammalian (red) meat or mammalian products that are **delayed (hours)**, or are linked to tick bites, cetuximab or a carbohydrate epitope. This holds even if the word "alpha-gal" is absent, and even before 2009 when the cause was not yet known.
- **c.** It studies ticks, chiggers or other ectoparasites as a cause of alpha-gal sensitization, or alpha-gal in tick saliva or tissues.
- **d.** It studies the immune mechanism of AGS: IgE, IgG or IgM to alpha-gal in the context of alpha-gal allergy, basophils or mast cells, animal models of AGS, or links between alpha-gal sensitization and other diseases (for example coronary atherosclerosis, blood group B).
- **e.** It is a review, guideline, survey of clinicians or the public, case report, conference abstract, thesis, app, news item or educational piece mainly about AGS.
- **f.** It is a general paper (for example on food allergy, anaphylaxis or urticaria) whose **title** names alpha-gal/AGS/red-meat allergy, **or** whose abstract contains at least one sentence that gives a finding, number or recommendation specific to AGS.

### 3.2 EXCLUDE: the record is not about alpha-gal syndrome

EXCLUDE the record if **any** of these is true:

- **g.** Fabry disease, α-galactosidase A deficiency or the GLA gene. This is a different disease that shares the abbreviation "alpha-gal".
- **h.** Meat allergy explained by **another allergen** and not tested for alpha-gal. Examples: pork–cat syndrome (cat and pork serum albumin), bovine serum albumin, myoglobin, tropomyosin, chicken meat, fish, cow's milk proteins.
- **i.** Alpha-gal as a glycan **without allergy or IgE**. Examples: xenotransplantation and natural anti-Gal antibodies, cancer vaccines or immunotherapy using alpha-gal epitopes, alpha-gal in the serology of Chagas disease, malaria or other infections, glycosyltransferase biochemistry, glycoengineering of drugs.
- **j.** AGS appears **only in passing**. For example, it is one item in a list of causes, it is ruled out in a differential diagnosis, or it is named only in a list of keywords.
- **k.** Unrelated records: editorial board pages, indexes, unrelated topics.

### 3.3 UNCLEAR

Use UNCLEAR **only** when there is no abstract and the title does not let you decide. Examples: "Meat allergy", "Commentary", "Reply", "Drug safety".

Do **not** use UNCLEAR when an abstract is available. Decide INCLUDE or EXCLUDE, and use the `confidence` column to show doubt.

### 3.4 Quick decision guide

| If the record… | Decision |
|---|---|
| mentions alpha-gal and IgE, allergy, sensitization, anaphylaxis or meat reactions | INCLUDE |
| describes delayed reactions to red/mammalian meat, even without the word alpha-gal | INCLUDE |
| is about pork–cat syndrome or albumin-related meat allergy, without alpha-gal testing | EXCLUDE |
| is about Fabry disease or α-galactosidase A | EXCLUDE |
| uses alpha-gal in xenotransplantation, cancer immunotherapy or infection serology, with no allergy | EXCLUDE |
| mentions AGS once in a long list or only to rule it out | EXCLUDE |
| has no abstract and an ambiguous title | UNCLEAR |

## 4. Question B: topics (7 columns, each 0 or 1)

- Code a topic **1** if it is a **main topic** of the record: in the title, the aim, the methods or a main result. Code it **0** if the topic is only mentioned as background. For example, "AGS is caused by tick bites" in the first sentence does **not** make the record a Vectors record.
- A record can have **several** topics (usually 1–3). It can also have **none** (all 0), for example a record about AGS in general with no specific angle.
- If relevance is **EXCLUDE**, code **all 7 topics 0**.
- If relevance is **UNCLEAR**, code the topics that the title shows, or all 0.

| Column | Topic | Code 1 when the record's main content is about… | Code 0 when… |
|---|---|---|---|
| `T_vectors` | Vectors & tick sensitization | ticks, chiggers or other ectoparasites as a cause of AGS; tick species; tick-bite history as a risk factor; alpha-gal in tick saliva or gut; tick ecology or distribution in relation to AGS; tick-bite prevention | ticks are only named as the known cause in the background |
| `T_immunology` | Immunology & mechanisms | IgE, IgG or IgM responses to alpha-gal; B cells, T cells, basophils, mast cells; why reactions are delayed (glycolipids, digestion); animal or cell models; cross-reactivity (e.g. blood group B); epitope structure | a specific IgE test is used only to diagnose patients (that is Clinical) |
| `T_clinical` | Clinical features & diagnosis | symptoms and presentations (urticaria, anaphylaxis, gastrointestinal-only forms, other organ involvement), case reports and case series, cofactors (alcohol, exercise), diagnostic tests (specific IgE, skin tests, basophil activation test, oral challenge), differential diagnosis | |
| `T_drugs` | Drugs, biologics & transfusion | reactions to, or safety of, cetuximab, heparin, gelatin-containing vaccines or colloids, pancreatic enzymes, other mammal-derived medicines or excipients; blood products and transfusion | |
| `T_cardio` | Cardiovascular & perioperative | bioprosthetic heart valves, cardiac surgery, perioperative or anaesthesia management, perioperative anaphylaxis; coronary or other cardiovascular disease linked to alpha-gal | |
| `T_epi` | Epidemiology & public health | prevalence, incidence or seroprevalence; geographic distribution; population risk factors; surveillance and case definitions; burden estimates; awareness or knowledge surveys of clinicians or the public; health policy | a case report merely states where the patient lives |
| `T_management` | Management & quality of life | avoidance diets and food labelling for patients; desensitization or immunotherapy; omalizumab or other treatment; natural history and loss of sensitization; patient education, apps; quality of life, psychological or economic impact | the only management mentioned is "the patient was advised to avoid meat" in a case report |

## 5. Output format (follow exactly)

Return **one CSV code block** and nothing else. Use exactly this header, in this order:

```
record_id,relevance,T_vectors,T_immunology,T_clinical,T_drugs,T_cardio,T_epi,T_management,confidence,reason
```

- `record_id`: copied exactly from the input (for example `AGS017`).
- `relevance`: `INCLUDE`, `EXCLUDE` or `UNCLEAR` (capital letters).
- the 7 topic columns: `0` or `1` only. No blanks, no "yes/no".
- `confidence`: `HIGH`, `MEDIUM` or `LOW`.
- `reason`: at most 15 words, in English, in double quotes, naming the rule you applied (for example `"3.1a: IgE to alpha-gal after cetuximab"` or `"3.2h: pork-cat syndrome, albumin, no alpha-gal"`).

Before you answer, check that:

1. the number of data rows equals the number of records in the input file;
2. every `record_id` appears once;
3. every EXCLUDE row has all 7 topics at 0.

If the reply would be too long, return the first 25 rows, then wait for me to say "continue".

## 6. Worked examples (invented records, not from the file)

| Title (and abstract summary) | Output |
|---|---|
| "Delayed urticaria 4 hours after eating beef in a hunter with many tick bites" (case report; sIgE to alpha-gal 12 kU/L) | `INCLUDE,1,0,1,0,0,0,0,HIGH,"3.1a/b: delayed beef reaction, tick bites, alpha-gal IgE"` |
| "Anti-Gal antibodies and rejection of pig kidney xenografts" | `EXCLUDE,0,0,0,0,0,0,0,HIGH,"3.2i: xenotransplant anti-Gal, no allergy"` |
| "Pork-cat syndrome in a cat owner" (IgE to cat albumin Fel d 2) | `EXCLUDE,0,0,0,0,0,0,0,HIGH,"3.2h: albumin cross-reactivity, no alpha-gal"` |
| "Seroprevalence of alpha-gal IgE among 2,000 blood donors in Virginia" | `INCLUDE,0,0,0,0,0,1,0,HIGH,"3.1a: alpha-gal IgE seroprevalence"` |
| "Heparin anaphylaxis during valve replacement in a patient with alpha-gal syndrome" | `INCLUDE,0,0,1,1,1,0,0,HIGH,"3.1a: heparin reaction in AGS, cardiac surgery"` |
| "Meat allergy" (no abstract available) | `UNCLEAR,0,0,0,0,0,0,0,LOW,"3.3: title only, mechanism unknown"` |
| "Idiopathic anaphylaxis treated with dupilumab" (work-up negative for AGS, mastocytosis, food allergy) | `EXCLUDE,0,0,0,0,0,0,0,MEDIUM,"3.2j: AGS only ruled out"` |

## 7. How to run this

Start a **new, empty conversation** for each batch. Paste these instructions and attach **only** that batch's CSV file.
