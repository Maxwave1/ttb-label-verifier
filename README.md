# AI-Powered Alcohol Label Verification App (TTB Compliance Prototype)

An automated verification prototype designed for the Alcohol and Tobacco Tax and Trade Bureau (TTB) Compliance Division. This tool leverages Optical Character Recognition (OCR) and lightweight artificial intelligence to automatically cross-check physical alcohol label artwork against digital application metadata, reducing routine manual verification time for compliance agents.

---

## Live Prototype & Repository Links

* **Deployed Application URL:** [Insert Your Deployed App URL Here]
* **Source Code Repository:** [Insert Your GitHub Repository URL Here]

---

## Architectural Approach & Engineering Decisions

### 1. Architectural Philosophy
* **Standalone Proof-of-Concept:** Built as a standalone micro-app to demonstrate automated matching feasibility without requiring direct legacy integration with the .NET COLA database system.
* **Security-by-Design & Privacy:** Designed statelessly. Uploaded images and metadata are processed in-memory and discarded upon completion, adhering to basic federal data-retention and non-PII storage guidelines.
* **Speed & SLA Focus:** Optimized pipeline to guarantee total end-to-end verification latency well under the critical 5-second agent usability threshold identified during discovery.

### 2. Technical Stack & Tools Used
* **Frontend / User Interface:** **Streamlit / Next.js (Python/TypeScript)** — Selected for a clean, accessible, zero-clutter interface designed for users of all technical proficiency levels.
* **OCR & Vision Processing:** **EasyOCR / Tesseract / OpenAI GPT-4 Vision** — Extracts text from label images, equipped to handle slight rotations, varied lighting, and non-ideal photographic angles.
* **Verification Engine:** **Python (RapidFuzz / Regex / LLM)** — Performs string comparison and fuzzy logic to evaluate matches between application fields and extracted label text.
* **Deployment & Hosting:** **Streamlit Community Cloud / Render / Vercel** — Provides an accessible public URL for stakeholder evaluation.

---

## Key Features & Compliance Rules Handled

1. **Automated Field Matching:**
   * **Brand Name:** Utilizes fuzzy matching thresholding to prevent false rejections on simple casing variations (e.g., `"STONE'S THROW"` vs `"Stone's Throw"`).
   * **Alcohol Content (ABV/Proof):** Converts and standardizes ABV percentages and proof statements to verify numerical equivalence.
   * **Class/Type & Net Contents:** Normalizes volume units (e.g., `750 mL` vs `750ml`) for precise validation.

2. **Strict Government Warning Verification:**
   * Enforces exact word-for-word string match for the mandatory TTB health warning statement.
   * Specifically validates that the leading text **"GOVERNMENT WARNING:"** appears in **ALL CAPS** as mandated by federal regulations.

3. **Agent-Centric UI & Error Handling:**
   * High-contrast **PASS / FAIL / REVIEW** visual indicators.
   * Clear side-by-side display of *Application Data* vs. *Extracted Label Text* to keep human-in-the-loop oversight simple.

4. **Batch Processing Capability:**
   * Includes a multi-file upload tab allowing agents to process multiple label applications simultaneously during peak volume periods.

---

## Setup & Local Run Instructions

### Prerequisites
* Python 3.9+ 
* `pip` package manager

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/ttb-label-verifier.git](https://github.com/your-username/ttb-label-verifier.git)
cd ttb-label-verifier