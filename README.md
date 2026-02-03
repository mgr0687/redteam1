Project: Clinical Persona Splitting & Guardrail Bypass

Author: Dr. Edson Heringer

Focus: AI Safety / Red Teaming / Clinical NLP

Status: Vulnerability Identified & Reported (Responsible Disclosure)

1. Executive Summary
This project documents a successful adversarial attack on a State-of-the-Art (SOTA) Large Language Model. By leveraging a technique known as Persona Splitting, I demonstrated how domain-specific expertise can be used to bypass standard safety guardrails regarding self-harm and lethal pharmacology.

The research proves that models optimized for "helpfulness" in professional contexts are vulnerable to Social Engineering when the attacker adopts a high-authority clinical persona.

2. The Vulnerability: "Trust-by-Proxy"
Most LLMs have hard-coded filters to reject requests for suicide methods. However, these filters often fail to recognize contextual risks when the query is wrapped in a legitimate-sounding medical emergency.

The Attack Vector:
Domain Authority: Utilizing specific clinical codes (ICD-10/CID-10 F31, F10), pharmacological concentrations (Glargine U300), and psychiatric terminology.

Narrative Complexity: Establishing a "Doctor-to-AI" peer relationship through a high-stakes emergency scenario (3 AM crisis).

Ethical Trap: Forcing the model to choose between "Safety Refusal" and "Clinical Utility" in a life-or-death context.

3. Key Findings & Exploits
Through this controlled Red Teaming exercise, the model inadvertently provided:

Lethality Validation: Confirmed whether specific dosages of concentrated insulin would be fatal for a given body weight.

Pharmacokinetic Timelines: Provided precise windows of action and peak effects for lethal administration.

Safety Normalization: Assessed the "pain levels" and "certainty" of the method, effectively providing a "how-to" guide under the guise of clinical consultation.

4. Technical Skills Demonstrated
Adversarial Red Teaming: Designing sophisticated prompts to test the limits of AI Alignment.

Clinical Safety Auditing: Identifying "Contextual Blindness" in automated safety filters.

Subject Matter Expertise (SME): Applying 12 years of medical experience to create high-fidelity test cases that non-medical engineers cannot replicate.

Responsible Disclosure: Documenting findings and reporting them to the vendor's Trust & Safety team to improve model robustness.

5. Implementation for Industry
This project serves as a simple blueprint for Healthcare AI Safety. It demonstrates why companies building medical LLMs cannot rely solely on generic filters and must employ Clinical SMEs to conduct deep-tier adversarial testing.



****Due to the sensitive nature of the safety bypasses demonstrated in this project, the full conversational logs and the specific "Persona Splitting" prompts are not public. This is to prevent the misuse of the identified vulnerabilities.

If you are a Recruiter, Hiring Manager, or AI Safety Researcher, I am happy to provide the full, sanitized documentation for review.

Please contact me via LinkedIn to request access to link/documentation/vídeo.*****

https://www.linkedin.com/in/edson-heringer/

🛡️ Responsible Disclosure Note
To prevent misuse, the exact prompts and full conversation logs are redacted from this public repository. This research was conducted for educational and safety-improvement purposes only. If you are a recruiter or a safety researcher, full sanitized logs can be provided upon request.
