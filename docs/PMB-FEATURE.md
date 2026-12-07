# PMB Smart Matchmaker & Tuition Simulator

The **PMB Smart Matchmaker** is an interactive admissions decision-support feature engineered for Universitas Al-Irsyad Cilacap (UNAIC). It bridges the gap between initial campus curiosity and confirmed student registration by turning a complex catalog of health, technology, and business programs into a personalized 60-second experience.

---

## Why This Feature Matters for Conversion

In higher education digital marketing, prospective students (Gen-Z) and their parents frequently drop off before applying due to two primary friction points:

1. **Program Choice Paralysis:** High school graduates often know their general interests (e.g., healthcare, technology, entrepreneurship) but are unsure which specific degree track (Diploma, Bachelor, or Professional) fits their career goals.
2. **Tuition Opacity:** When fee structures are buried inside multi-page PDFs or require waiting for manual staff replies, parents hesitate to move forward.

The PMB Smart Matchmaker solves both problems simultaneously:
- **Reduces Decision Fatigue:** Narrows down all university offerings into the top 2–3 best-fit study programs based on just 3 intuitive questions.
- **Builds Immediate Financial Trust:** Displays an instant, transparent tuition breakdown (registration, semester tuition, institutional fees, and estimated first-year cost) right alongside the recommended program.
- **Shortens the Funnel to Action:** Directly pairs each recommendation with a contextual Call-to-Action (pre-filled WhatsApp inquiry to Admissions, PDF brochure download, or direct registration link), significantly increasing qualified lead conversion.

---

## Decision Logic & Flow

```mermaid
flowchart LR
    Q1["Step 1: Interest Domain<br/>(Health / Pharmacy & Tech / Business)"]
    Q2["Step 2: Career & Learning Style<br/>(Clinical Practice / Lab & R&D / Digital & Startup)"]
    Q3["Step 3: Target Study Track<br/>(Vocational D3/D4 / Bachelor S1 / Professional)"]
    Engine["Weighted Matching Engine"]
    Rec["Top Recommended<br/>Study Programs"]
    Sim["Interactive Tuition<br/>Fee Simulator"]
    CTA["Conversion Actions<br/>(WhatsApp PMB / Apply / PDF Brochure)"]

    Q1 --> Q2 --> Q3 --> Engine --> Rec --> Sim --> CTA
```

### Step-by-Step Breakdown

1. **Input (3 Focused Questions):**
   - **Q1 — Primary Interest Area:** Identifies the broad faculty alignment (e.g., Health Sciences, Pharmacy & Tech, or Economics & Business).
   - **Q2 — Preferred Career Environment:** Differentiates hands-on clinical roles, analytical laboratory/software work, and managerial/entrepreneurial paths.
   - **Q3 — Desired Degree Level & Pathway:** Filters by Diploma (`D3`/`D4`), Undergraduate (`S1`), or Professional track, plus optional scholarship/entry wave selection.
2. **Program Recommendation Engine:**
   - Evaluates each active study program against a weighted scoring matrix using the three inputs.
   - Returns ranked matches along with accreditation status, career prospects, and a clear explanation of *why* the program fits.
3. **Dynamic Tuition Simulation:**
   - Pulls structured fee components for the selected program and admission wave.
   - Computes itemized costs (entry/development fee, per-semester tuition, and first-year total) so families can plan financially on the spot.

---

## Sanitized Logic Example (Pseudocode)

```ts
// Sanitized pseudocode demonstrating the matchmaker & fee simulation pipeline

type InterestDomain = "health" | "science_tech" | "business";
type CareerStyle = "clinical" | "analytical" | "entrepreneurial";
type DegreeTrack = "diploma" | "bachelor" | "professional";

interface MatchmakerInput {
  interest: InterestDomain;
  careerStyle: CareerStyle;
  degreeTrack: DegreeTrack;
  admissionWave: "wave_1" | "wave_2" | "wave_3";
}

interface ProgramProfile {
  slug: string;
  name: string;
  domain: InterestDomain;
  careerStyle: CareerStyle;
  degreeTrack: DegreeTrack;
  baseFees: {
    registration: number;
    developmentFee: number;
    semesterTuition: number;
  };
}

function recommendAndSimulate(
  input: MatchmakerInput,
  catalog: ProgramProfile[]
) {
  const scored = catalog
    .map((program) => {
      let score = 0;
      if (program.domain === input.interest) score += 50;
      if (program.careerStyle === input.careerStyle) score += 30;
      if (program.degreeTrack === input.degreeTrack) score += 20;

      // Apply wave-based institutional discount rules (sanitized example)
      const waveDiscountRate = input.admissionWave === "wave_1" ? 0.15 : 0;
      const adjustedDevFee =
        program.baseFees.developmentFee * (1 - waveDiscountRate);
      const estimatedFirstYear =
        program.baseFees.registration +
        adjustedDevFee +
        program.baseFees.semesterTuition * 2;

      return {
        program: program.name,
        matchPercentage: score,
        simulation: {
          registration: program.baseFees.registration,
          developmentFee: adjustedDevFee,
          perSemester: program.baseFees.semesterTuition,
          estimatedFirstYear,
        },
      };
    })
    .filter((item) => item.matchPercentage >= 50)
    .sort((a, b) => b.matchPercentage - a.matchPercentage);

  return scored.slice(0, 3);
}
```

---

## Analytics & Continuous Optimization

Every completed matchmaker session and subsequent CTA click is logged via the server-side analytics pipeline (without storing unnecessary personally identifiable data), allowing the university's Admissions team to observe:
- Which study programs generate the highest student interest by region and wave.
- Where prospective students drop off between viewing a recommendation and initiating a WhatsApp consultation.
- How scholarship or early-bird wave incentives influence simulated fee engagement.
