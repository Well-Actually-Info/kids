# Well Actually Kids (`Well Actually Trường học`)

> **Scope Isolation (`[SCOPE: WA-KIDS-FORK]`):** Dedicated repository for **Well Actually Kids** (Nutrition Institute & school lunch-tray pilot, users `< 16`). Strictly isolated from the adult/clinical main app (`Well-Actually-Info/wellactually`) per `AGENTS.md` and Vietnam Law 91/2025/QH15.

## Included Simulations (Interactive HTML Prototypes)
- [`simulations/well-actually-kids-user.html`](simulations/well-actually-kids-user.html) — **Cổng Gia đình (Phụ huynh & Học sinh):** `Măng non` garden progression, food sticker collection, peanut/allergy hard-block preview, Law 91/2025 parent-guardian consent controls, and teen poll (`11–14` tuổi).
- [`simulations/well-actually-kids-nutritionist.html`](simulations/well-actually-kids-nutritionist.html) — **Cổng Chuyên gia & Nhà trường (Nutritionist & Giáo viên):** weighed school lunch tray workflow, missing-nutrient guard (`CHƯA ĐỦ DỮ LIỆU`), allergy lock verification, and parent Q&A moderation.

## Non-Negotiable Guardrails
1. **Never merge into main adult app (`wellactually`):** Separate codebase, database, and `<16` guardian consent flow.
2. **Nutrition truth:** Values must trace to curated food composition tables (`VN FCT 2007`, NIN table subject to licensing) — never LLM guesses; display `CHƯA ĐỦ DỮ LIỆU` when null.
3. **Clinical & Privacy (`Law 91/2025`, `Decree 356/2025`, `Decree 98/2021`):** Non-SaMD wellness/nutrition tracking only; enforce verifiable guardian consent before logging `<16` student meals; suppress aggregated class/group insights when `< 5` students.
4. **Governance (`P = Bao`):** All production releases, external partner shares, and AI/provider spend require explicit Bao approval.
