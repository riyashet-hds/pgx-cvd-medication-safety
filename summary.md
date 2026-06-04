# Pharmacogenomics-Guided Medication Safety in CVD: A Written Summary

This is a short walkthrough of the report in `essay.pdf`. It covers the same plan in readable form, with the
data-fabric table and the reference list.

## Background and the healthcare problem

The UAE National Genome Strategy launched in March 2023 as a ten-year framework. The Emirati Genome Program
is its delivery vehicle, and it has collected more than 700,000 samples for population-scale analysis. This
report sits in that implementation space and scopes one question: medication safety in cardiovascular care.

Cardiovascular disease is the leading cause of death in the UAE, and coronary disease presents earlier than
in Western populations. Antiplatelet therapy after a stent is a high-leverage decision. A single global
prescribing rule cannot be assumed for a highly multi-ethnic resident population.

## The decision point

Consider a patient who undergoes percutaneous coronary intervention after a heart attack and receives a
stent. Within hours, the team must choose an oral antiplatelet. The choice is clopidogrel versus ticagrelor
or prasugrel, guided by the patient's CYP2C19 phenotype. Poor and intermediate metabolisers do not activate
clopidogrel well, so the 2022 CPIC guideline recommends an alternative for them.

The preferred pathway is pre-emptive. Many patients already hold a CYP2C19 result from Emirati Genome
Program testing, available to the prescriber through the EHR and health-information-exchange layer. For
patients without a prior result, a rapid reactive test serves as a fallback during admission. This route
matters for non-citizen residents, who may not be represented in the national genome program.

## The six-row data fabric

Sound decision support needs more than a genotype. Six data types converge into one decision-grade record.

| Data type | Method | Clinical decision | Expected benefit | KPI |
|---|---|---|---|---|
| Genomic (WGS or targeted PGx panel) | Variant calling, then PharmCAT and CPIC star-allele translation | Assign CYP2C19 metaboliser status to inform P2Y12 inhibitor choice | Reduces clopidogrel mismatching for the ~47% PM/IM share of UAE patients | Share of ACS-PCI patients with a CYP2C19 result before the DAPT order |
| EHR / HIE (Malaffi, NABIDH) | HL7 FHIR Genomics + CDS Hooks at e-prescribing | Surface the CPIC-aligned recommendation at the prescribing moment | Zero-touch decision support; less manual pharmacist alerting | CDS-to-prescription concordance rate |
| Medication and claims | Longitudinal medication-exposure and refill modelling | Confirm the prescribed agent, dose, and adherence at 90 and 365 days | Measures real-world fidelity beyond discharge | 90- and 365-day DAPT adherence rate |
| Laboratory (troponin, lipids, renal, haemoglobin, platelets) | Clinical risk-modifier stratification | Identify renal impairment and bleeding-risk modifiers | Refines drug choice beyond genotype alone | Lab-result completeness at the DAPT decision |
| Patient-reported outcomes (BARC bleeding, EQ-5D, confidence) | Standardised PROM instruments at 30, 90, and 365 days | Capture safety, quality of life, and experience after discharge | Aligns with the safety-first preference of UAE patients | PROM response rate; bleeding and quality-of-life scores |
| Demographic and ancestry variables | Structured intake fields; subgroup calibration and fairness audit | Support ancestry-aware phenotype interpretation | Reduces misclassification from Middle-East under-representation in reference tables | Ancestry-field completeness; concordance by subgroup |

## Health data science methods

Four methods operationalise the data fabric. First, variant calling with PharmCAT and CPIC translation
produces the CYP2C19 phenotype, standardised against curated rules. Its limit is that variant nomenclature
lags behind discovery, so novel Emirati alleles may not yet be mapped.

Second, rules-based clinical decision support fires the CPIC recommendation at e-prescribing through HL7
FHIR Genomics and CDS Hooks. A community-hospital program showed high best-practice-advisory compliance with
this approach. The risk is alert fatigue if tuning is poor.

Third, risk-adjusted outcome modelling checks whether genotype-guided prescribing changes outcomes after
adjusting for baseline risk. Interpretable regression suits the small early pilot, and feature attribution
supports clinical review rather than automated prescribing. The limit is the need for UAE-representative
training data, since models trained on European cohorts can miscalibrate.

Fourth, Arabic clinical natural language processing extracts bleeding events, adherence, and intolerance
signals from free-text notes. The barrier is that annotated Arabic clinical corpora are scarce, and dialect
adds complexity.

## Evidence

Three sources anchor the plan. Al-Mahayri et al. (2022) provide local feasibility: a 160-patient UAE pilot
where 46.9% qualified for a CPIC-aligned recommendation to avoid clopidogrel. The PREPARE trial (Swen et
al., 2023) provides clinical-outcome evidence, with a roughly 30% reduction in clinically relevant adverse
drug reactions under genotype-guided care, though it was conducted mainly in European systems. The NHS
England CYP2C19 stroke pilot provides an operational playbook for laboratory-network design, turnaround, and
workforce training. No single model transplants unchanged into a multi-ethnic Gulf population.

## Challenges and mitigations

The report names eight risks, each with a mitigation:

1. Reference-database bias and clinical-utility transfer, mitigated by a UAE clinical variant board with
   three activation conditions.
2. Consanguinity-driven allele-frequency shifts, mitigated by ancestry-stratified variant interpretation.
3. Limited Malaffi and NABIDH interoperability, mitigated by a FHIR Genomics bridge service.
4. The MOHAP Software-as-a-Medical-Device regulatory timeline, mitigated by early engagement and shadow-mode
   running.
5. Tiered consent and return of secondary findings, mitigated by a layered consent form aligned with the
   data-protection law.
6. Patient trust and cost, mitigated by payer reimbursement as an evaluated outcome.
7. Workforce capacity, mitigated by a pilot-specific training package with academic partners.
8. Equity for non-citizen residents, mitigated by the reactive point-of-care pathway and a parallel resident
   variant reference.

## Implementation recommendation

The recommended next step is EGP-C1, a 12-month feasibility and implementation pilot rather than an outcomes
trial. It would test the CYP2C19-guided pathway in two Abu Dhabi centres, enrolling 500 to 1,000 ACS-PCI
patients. The first phase would stand up a variant board, a Malaffi-integrated CDS running in shadow mode,
and a tiered consent framework. Success would be measured against five KPIs covering process, prescribing
concordance, safety, patient experience, and an exploratory clinical outcome. If successful, EGP-C1 would
offer a scalable model for translating the National Genome Strategy into measurable prescribing and safety
improvements.

## References

1. UAE Genome Council (2023). *UAE National Genome Strategy*. Official UAE government portal.
2. M42 Health (2026). *Emirati Genome Program*.
3. Emirates Genome Council (2026). *Initiatives of the Emirates Genome Council*.
4. Shehab, A., et al. (2023). Prevalence of cardiovascular risk factors and 10-year risk for coronary heart
   disease in the UAE. *Current Diabetes Reviews*, 19, e210422203892.
5. Al-Mahayri, Z. N., et al. (2022). Pharmacogenomics implementation in cardiovascular disease in a highly
   diverse population. *Human Genomics*, 16, 42.
6. Abbas, M. O., et al. (2025). Knowledge and views of patients with cardiovascular disease toward
   pharmacogenomics in the UAE. *Clinical and Translational Science*, 18, e70300.
7. Lee, C. R., et al. (2022). CPIC guideline for CYP2C19 genotype and clopidogrel therapy: 2022 update.
   *Clinical Pharmacology and Therapeutics*, 112, 959–967.
8. Gurbel, P. A., et al. (2024). A routine bedside CYP2C19 genotype assessment program for antiplatelet
   therapy guidance in a community hospital. *Journal of Thrombosis and Thrombolysis*, 57, 566–575.
9. United Arab Emirates (2021). *Federal Decree-Law No. 45 of 2021 on the protection of personal data*.
10. Department of Health Abu Dhabi (2024). *Abu Dhabi Healthcare Information and Cyber Security Standard
    (ADHICS v2.0)*.
11. United Arab Emirates (2019). *Federal Law No. 8 of 2019 on medical products, pharmacy profession and
    pharmaceutical establishments*.
12. Alqasrawi, M. N., et al. (2025). Pharmacogenomic insights into atorvastatin and rosuvastatin adverse
    effects in the UAE's multiethnic population. *Human Genomics*, 19, 44.
13. Swen, J. J., et al. (2023). A 12-gene pharmacogenetic panel to prevent adverse drug reactions (PREPARE).
    *The Lancet*, 401, 347–356.
14. North West Genomic Medicine Service Alliance (2025). *Clopidogrel pilot project: CYP2C19 testing in
    stroke and TIA patients*. NHS England national pilot.
15. PHG Foundation (2025). *Early results from the CYP2C19 genotype testing pilot*.
16. NHS Pharmacogenomics and Medicines Optimisation Network of Excellence (2024). *Implementation guide
    (NICE HealthTech HTG724)*.
17. Guchelaar, H.-J., et al. (2025). Pharmacogenetic implementation studies: lessons learned from the
    PREPARE study. *Clinical Pharmacology and Therapeutics*, 118, 803–812.
