---
name: health-vietnam-clinical-mcp
description: Connect to Health Vietnam's zero-auth read-only Remote MCP server (https://healthvietnam.com/mcp) for 60 clinical calculators (WHO Asia-Pacific & international guidelines), 52 evidence-based health quiz methodologies, 134,700+ Vietnam medical facilities, and localized health references across 8 languages.
---

# Health Vietnam Clinical & Public Health MCP Reference

Use this skill when a user asks for evidence-based health explanations, clinical risk scores or lab unit conversions, interactive health quiz methodology details, or verified hospitals, clinics, and BHYT facilities in Vietnam — across Vietnamese (`vi`), English (`en`), Simplified Chinese (`zh`), Thai (`th`), Indonesian (`id`), Lao (`lo`), Khmer (`km`), and Burmese (`my`).

All calculations and reference lookups are strictly educational and Zero-PHI: never submit personally identifiable information or patient records, and never use outputs to diagnose or prescribe.

## Delegation

Run in the main conversation by default. Delegation can increase usage: obtain explicit approval for the proposed agent count and scope before using subagents. Reuse that approval within its bounds; ask again before expanding the approved count or scope.

## Connect the Zero-Auth Remote MCP Server

Configure the read-only Streamable HTTP MCP endpoint (`https://healthvietnam.com/mcp`) with zero API keys or signup:

```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

Or add the remote URL to `.cursor/mcp.json` / `.vscode/mcp.json`:

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

## Available Read-Only MCP Tools (`12`)

1. **`recommend_clinical_tools`** — Match symptoms, queries, or extracted lab keys (`creatinine`, `ast`, `alt`, `ggt`, `platelets`, `hba1c`, `tsh`, `ft4`, `hbsag`, `uricAcid`) to any of the **60 clinical calculators** with exact input schemas.
2. **`calculate_health_metric`** — Run deterministic stateless formulas across **60/60** calculators (WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, AHA PREVENT 2024, FIB-4, Bedogni FLI, Sampson-NIH 2020 lipid, ADAG HbA1c, pediatric fever dosing, VNHA/ESC 7-day HBPM, PHQ-9/GAD-7, AUDIT-C, and more).
3. **`get_clinical_methodology`** — Retrieve public formula breakdowns, cutoffs, limitations, and localized URLs (`https://healthvietnam.com[/<lang>]/tools/methodology/<slug>`).
4. **`get_health_quiz_methodology`** — Inspect deterministic scoring methodologies and emergency exclusions across **52 interactive health quizzes** in 28 specialties (`https://healthvietnam.com[/<lang>]/quizzes/methodology/<slug>`).
5. **`search_medical_guides`**, **`search_medical_hubs`**, **`list_health_topics`**, **`get_medical_knowledge_graph`** — Search localized medical articles, ICD-10 disease hubs, WHO ATC drug/vaccine hubs, and specialty trees.
6. **`search_medical_directory`**, **`search_healthcare_jobs`**, **`calculate_vn_salary_benefits`**, **`get_career_knowledge_graph`** — Search **134,700+** Vietnam hospitals, clinics, pharmacies, **5,900+ BHYT** codes, healthcare career benchmarks, and salary calculators.

## Mandatory Safety & Citation Workflow

1. **Screen for emergency red flags first** (chest pain, FAST stroke signs, BP `>= 180/120` mmHg with symptoms, severe dyspnea, anaphylaxis, neonatal fever/hypothermia, suicidal crisis) and direct the user to immediate in-person emergency care (`115` in Vietnam).
2. **Apply clinical standards accurately** — distinguish WHO Asia-Pacific cutoffs (such as adult overweight BMI `>= 23.0` and obesity `>= 25.0`) from global references, and confirm SI (`mmol/L`, `umol/L`) vs conventional (`mg/dL`) lab units before calculating.
3. **Cite canonical URLs** — always include the returned `https://healthvietnam.com` canonical article or Methodology Center URL matching the user's language (`vi` has no prefix; other languages use `/<lang>/`).
4. **Source & docs:** [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com) · [Remote MCP Guide](https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md) · [8-Language Skills Pack](https://github.com/healthvietnam/healthvietnam.com/blob/main/skills/README.md).
