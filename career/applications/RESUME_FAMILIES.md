# Résumé families: one résumé per kind of role

Owner: 💼 Industry. Purpose: stop building a new résumé for every posting. Pick the family by the job
title, use that PDF as is, and tailor only when a role is a top-three target or the posting asks for
something the family résumé does not show. Every PDF lives in `applications/resume/` and passes
`scripts/verify_documents.py`.

| Family | Use for titles like | Résumé |
|---|---|---|
| **A. AI governance and AI risk** | Director / VP / Lead of AI governance, AI risk, responsible AI, AI compliance, AI model risk governance (not quant validation) | `Yasir_Malik_Resume_MUFG_AIRiskGovernance_Director.pdf` |
| **A-JPM. AI governance at JPMorgan** | any JPMorgan AI governance, AI/ML governance, AI controls role | `Yasir_Malik_Resume_JPM_IPB_AIGovernance_Executive_210813571.pdf` |
| **B. Internal audit** | Audit Manager, Audit Director, IA VP, technology or data audit | `Yasir_Malik_Resume_SrDirector_IA_DataScience_AI.pdf` (JPM: `..._JPM_PB_WMS_AuditManager_210775470.pdf`) |
| **C. Controls assurance and tech risk (1LoD / GRC)** | Risk & Controls VP/Director, Controls Assurance, GRC, Control Management, issue management | `Yasir_Malik_Resume_JPM_CCB_TechRiskControls_Lead_210805523.pdf` (AI-lab GRC: `..._Anthropic_Controls_Specialist_SecurityGRC.pdf`) |
| **D. Data governance and data strategy** | Data Governance Director/CVP, Data Risk, Data Strategy, CDO office | `Yasir_Malik_Resume_JPM_Risk_DataStrategist_210766333.pdf` |
| **E. Business management and chief of staff** | Business Manager, F&BM VP, Chief of Staff, Supervisory Manager | `Yasir_Malik_Resume_JPM_BusinessManagement_VP.pdf` |
| **F. AI transformation and program leadership** | AI Transformation Director, Program/Portfolio Director, Controls Room | `Yasir_Malik_Resume_JPM_ControlsRoom_AITransformation_PM_210776406.pdf` |

Rules:
- One company, one family per application. If a company posts several roles in the same family,
  the same PDF goes to all of them.
- Tailor (a new builder) only for: the top three targets of the week, or a posting with a hard
  requirement the family résumé does not show.
- Never add a claim that is not on the record to make a family résumé fit.
- The daily list and the agent prompt name the family PDF for every row.
