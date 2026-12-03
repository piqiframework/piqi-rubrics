# CMS125 Breast Cancer Screening (dQM FHIR) rubric

`CMS125-FHIR-rubric.csv` is a measure-specific evaluation profile. It scores only the data
elements that the CMS125 FHIR measure reads, against the measure's own value sets. A record
that fails a scoring check here is a record the measure cannot see or count correctly.

The general USCDI rubrics in this repository ask whether a record is well formed. This one asks
whether it is usable for one quality measure.

## The measure

- **CMS125FHIR v1.0.000, Breast Cancer Screening:** a CMS digital quality measure (dQM),
  written in CQL on QI-Core. CMS publishes it as a draft dQM on eCQI:
  https://ecqi.healthit.gov/sites/default/files/dqm/draft/CMS125FHIR-v1.0.000-FHIR.html
- **The measure bundle** (CQL, ELM and value-set expansions) used to build the rubric:
  https://github.com/cqframework/dqm-content-qicore-2025 (CC0)

## How it was built

1. Read the measure's CQL and listed every data element its populations retrieve: age and sex
   (Initial Population), qualifying encounters, mammography reports (Numerator), and the
   conditions behind the exclusions.
2. Mapped each element to the Patient Clinical Model 1.0 (PAT_CLINICAL_V1), using stock SAMs
   only, so the reference engine needs no change.
3. Checked codes against the measure's own value sets where that decides whether the measure
   can see a record.
4. Put a code-validity check (`CONCEPT_ISVALID` or `CONCEPT_ISVALIDMEMBER`) before each
   `CONCEPT_INVALUESET` on the same attribute. The engine counts only codings that an earlier
   `$lookup` marked valid, so a value-set check with nothing before it never passes.
5. Marked as critical what the measure cannot work without, and as informational what is not
   a data defect. For example, an encounter type the measure does not count is informational.
6. Cited the CQL in each criterion's Description column.

## The 12 checks

| # | Data element | Check | Effect |
|---|---|---|---|
| 1 | Date of birth | Valid past date (Initial Population age) | Scoring, critical |
| 2 | Sex | Valid concept | Informational |
| 3 | Sex | In Federal Administrative Sex (SNOMED CT 248152002) | Scoring, critical |
| 4 | Encounter type | Valid in CPT, HCPCS or SNOMED CT | Scoring, critical |
| 5 | Encounter type | A CMS125 qualifying encounter | Informational |
| 6 | Encounter date | Valid past date | Scoring |
| 7 | Imaging procedure (mammography only) | Valid concept | Informational |
| 8 | Imaging procedure (mammography only) | In the CMS125 Mammography value set | Scoring, critical |
| 9 | Imaging report date | Valid past date, when present | Scoring |
| 10 | Condition | In ICD-10-CM or SNOMED CT | Scoring, critical |
| 11 | Condition onset | Populated (exclusions use `prevalenceInterval`) | Scoring |
| 12 | Imaging report status | Final, amended or corrected | Scoring, critical |

## Using it

- **Value sets** are named by mnemonic, for example `CMS125_MAMMOGRAPHY`, and hold no codes.
  Load their expansions from the measure bundle above or from VSAC. VSAC access needs a UMLS
  license, and the encounter value sets include CPT codes, which AMA licenses.
- **Description column:** the file adds it to the layout of the other rubrics. It explains
  each check's basis in the measure.

- **Running it on FHIR data:** convert each patient's FHIR Bundle to a PIQI message with the
  FHIRToPIQI templates from piqiframework/transformationTemplates, then score the messages with
  the PIQI reference application.
- **Real-world use:** the rubric is used this way to score real-life FHIR data from multiple
  practices on multiple EHRs.

## Notes

- **Mammography matching (checks 7–8)** applies to imaging reports whose procedure text
  matches `(?i)mammo|tomo`. Adjust the pattern if an EHR names mammograms differently.
- **The status check (12)** applies to every imaging report, not only mammograms, because the
  model cannot condition one attribute on another. Reports marked `entered-in-error` or
  `cancelled` are skipped.

Contributed by MDinteractive (dQMGrid project, https://dqmgrid.org).
