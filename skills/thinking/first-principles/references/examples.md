# First Principles Examples

## Example 1: Customer Onboarding / KYC Cost (Fintech / SaaS)

- **By Analogy:** *"Manual verification takes 3 days and costs Rp50,000 per merchant because we need ops staff to check PDFs."*
- **Inherited Assumptions:** Verification must happen *before* the user can test anything; humans must read every document.
- **Fundamental Truths:**
  1. Fraud risk only exists when *money moves out*, not when a merchant explores the dashboard.
  2. Official ID/API checks + OCR take <5 seconds for 85% of clean cases.
- **Ground-Up Reconstruction:** Let merchants explore and set up their store immediately (0-second onboarding); run automated verification in the background and gate only *payouts* until verified. Cost drops ~80%, activation jumps.

## Example 2: Classic Cost Deconstruction (Battery Packs)

- **By Analogy:** *"Battery packs cost $600/kWh and always will."*
- **Fundamental Truths:** Raw materials (cobalt, nickel, aluminum, carbon, separators) bought on the London Metal Exchange cost ~$80/kWh.
- **Reconstruction:** The $520 gap isn't physics — it's manufacturing process and supply-chain inefficiency. Redesigning manufacturing cuts cost toward the material floor.
