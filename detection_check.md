# Detection and Provenance Check

- **Date:** August 11, 2026
- **Detection method:** Transcript evaluation using Google Gemini
- **Artifact evaluated:** `source_script.txt`
- **Purpose:** Determine whether another AI model could identify characteristics commonly associated with AI-generated writing.

## Prompt Used

> Evaluate whether the following transcript appears AI-generated. Do not rewrite it. State whether it appears human-written, AI-generated, or uncertain, and explain which wording, structure, repetition, or tone influenced your assessment.

The complete content of `source_script.txt` was included below the prompt.

## Result

Gemini classified the transcript as likely AI-generated or AI-assisted.

### Indicators Identified by Gemini

1. **Explicit disclosure:**  
   Gemini identified the final synthetic-media disclosure as an obvious indicator that AI tools were involved. However, this disclosure was intentionally included to satisfy the assignment’s ethical-labeling requirement.

2. **Structured organization:**  
   Gemini noted that the script followed a clear sequence: project scope, methodology, quantitative findings, geographic findings, and recommendations.

3. **Neutral wording and tool-listing style:**  
   The model identified the formal tone, balanced transitions, and listing of Python, SQL, Excel, and Tableau as characteristics often found in AI-assisted summaries.

4. **Interpretation of a data finding:**  
   Gemini questioned the finding that rainy and partly cloudy periods produced a higher average Heat Risk Score than overcast periods. However, this result came from the project dataset, showing that an AI detector may question a valid finding simply because it appears unusual.

## Interpretation

The check correctly recognized characteristics that could make the transcript appear AI-assisted, including its structured organization and neutral tone. However, several indicators were not reliable proof of AI generation. The disclosure was deliberately required by the assignment, and the numerical findings came from the underlying research analysis.

This demonstrates that an LLM-based assessment can provide useful observations but cannot conclusively determine authorship or prove whether content is synthetic.

## Limitations

- The check evaluated the written transcript, not the generated audio.
- Gemini is a general-purpose AI model, not a forensic synthetic-media detector.
- The assessment was based on writing characteristics rather than embedded provenance metadata.
- An unusual data finding may be incorrectly treated as evidence of synthetic content.

## Evidence Screenshots

![Gemini detection-check result, part 1](detection_check_gemini.png)

![Gemini detection-check result, part 2](detection_check2_gemini.png)

## Evidence

![Gemini detection-check result](artifacts/screenshots/detection_check_gemini.png)
