# Custom Printed Label Pricing Calculator & Parametric Estimating Excel Template

<img width="1920" height="790" alt="Custom Printed Label Pricing Calculator & Parametric Estimating Excel Template overview" src="https://github.com/user-attachments/assets/328f1d5d-4596-4724-a13a-7e4818e30d4f" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)
![Excel: Microsoft 365 | Excel 2024](https://img.shields.io/badge/Excel-Microsoft%20365%20%7C%202024-217346)
![Architecture: Formula-Driven No-VBA](https://img.shields.io/badge/VBA-None-2251FF)
![Category: Print Estimating & CPQ](https://img.shields.io/badge/Tool-Print%20Estimating%20%26%20CPQ-0F766E)

A **Parametric Custom Printed Label Pricing Calculator and Cost-Estimating Excel Workbook (`.xlsx`)** built for label converters, commercial print estimators, inside sales teams, packaging buyers, and Web-to-Print CPQ analysts. It connects custom label dimensions (`0.5` to `24.0` inches wide by `0.5` to `12.0` inches high), fixed prepress/setup fees, area-elastic substrate costing, production run rates, six configurable quantity-discount tiers, competitor price benchmarks, and automated tier-boundary stress tests inside one structured, macro-free spreadsheet.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/custom-label-pricing-calculator/) — Explore a representative custom label quote simulation in your browser to see how label area, quantity tiers, and unit-price decay behave. This browser trial demonstrates the problem-solving process; it does not include the full five-worksheet Excel architecture, centralized parameter governance, editable competitor benchmark library, or 36-case model stress-testing suite.

**Use the Excel workbench:** [Get the Parametric Custom Label Pricing Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/whpeug?utm_source=github&utm_medium=GitHub%20README) — Calibrate your own press run rates, substrate costs, setup fees, discount schedules, and competitor benchmark observations offline inside a reusable Configure-Price-Quote (CPQ) file.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience that lets you preview how label dimensions and order quantities flow through a parametric quoting curve before adopting the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline estimating tool structured across five coordinated worksheets—separating front-end quoting, centralized parameters, calculation logic, competitor benchmark records, and boundary stress testing.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring parametric label quoting and quantity-break unit-price mechanics online | Running recurring offline B2B label estimating, cost calibration, and CPQ governance |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/whpeug?utm_source=github&utm_medium=GitHub%20README)) |
| **Privacy & Offline Use** | Runs in a web browser; use fictional rates and specs only | Runs offline on your local computer; proprietary press rates, MSI costs, and vendor quotes stay in your own files |
| **Save & Reuse Custom Press Profiles** | Session-based trial only | Save unlimited local copies for different presses (e.g., digital vs. flexo), substrates, or pricing revisions |
| **Centralized Cost & Tier Configuration** | Representative preset parameters | Dedicated Parameter Configuration sheet controlling setup fees, minimum order charge, area elasticity, run rates, 6 tiers, and positioning factor |
| **Dimensional Area & Elasticity Engine** | Representative calculation preview | Full Pricing Engine separating fixed setup, power-law area-elastic substrate cost, and variable run cost |
| **6-Tier Volume Discount & Boundary Protection** | Simplified tier display | Configurable 6-tier schedule with tier-boundary continuity checks to prevent total-price reversals |
| **Editable Competitor Benchmark Library** | Limited reference display | Dedicated Competitor Benchmark sheet for logging comparable market quotes (e.g., Wizard Labels, Consolidated Label) |
| **Automated Model Stress Testing** | — | Dedicated Model Validation sheet structured around 36 test cases auditing monotonicity, unit-price decay, and benchmark fit |
| **Formula Transparency & Macro-Free Design** | Fixed web interface | Inspectable native modern Excel formulas (`LET`, `LAMBDA`, `MAP`, `XLOOKUP`, `FILTER`, `VSTACK`, `TAKE`, `DROP`); zero VBA macros |

*Note: Current pricing, licensing, and delivery details for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/whpeug?utm_source=github&utm_medium=GitHub%20README).*

---

## What It Helps You Track

In commercial label converting, multiplying width by height by quantity misses setup amortization, non-linear area economics, and tier-boundary anomalies. This workbook structures six recurring **print estimating and B2B label quoting** challenges into one traceable model:

| User Question / Print Quoting Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **How do custom label dimensions affect true substrate and die-cut pricing?** | Computes label area ($A = W \times H$ in $\text{in}^2$) and applies a configurable area elasticity coefficient ($\alpha$) in the Pricing Engine. | Models non-linear dimensional cost scaling across micro-labels (`0.5" x 0.5"`) through large drum labels (`24" x 12"`). |
| **How do we keep short-run and minimum orders profitable?** | Separates fixed prepress/plate setup fees and minimum order charges (MOC) from variable material and per-1,000 impression run rates. | Establishes an explicit commercial floor price and highlights setup-to-run cost absorption on small orders. |
| **How do we structure 6 volume discount tiers without total-price reversals?** | Evaluates order quantities (`1` to `1,000,000`) across six configurable quantity tiers paired with boundary-protection and monotonicity checks. | Prevents cliff-edge anomalies where crossing a tier threshold (e.g., `100` vs. `101` labels) lowers the total invoice value. |
| **How do our calculated quotes compare against online label competitors?** | Stores comparable market quotes by width, height, and quantity in the Competitor Benchmark sheet and applies a configurable positioning factor ($k_c$). | Benchmarks calculated quotes against observed market rates while respecting internal cost baselines and variance tolerance rules. |
| **How can inside sales show buyers the savings of ordering larger quantities?** | Generates side-by-side total order price, unit price per label, active discount tier, and multi-quantity break comparisons in the Quotation Calculator. | Supports structured upselling to the next volume tier without offering arbitrary ad-hoc discounts. |
| **How do we verify pricing integrity after changing material costs or discounts?** | Routes parameter updates through the dedicated Model Validation sheet to audit boundary continuity, unit-price behavior, and benchmark fit. | Catches unintended pricing regressions before new rate cards reach sales reps or live customer RFQs. |

---

## Quick Start Workflow

The workbook follows a one-directional Configure-Price-Quote (CPQ) workflow—**Parameter Configuration -> Quotation Calculator & Pricing Engine -> Competitor Calibration -> Model Validation**—so estimators can calibrate and quote cleanly in four steps:

### Step 1: Calibrate Production Cost Parameters & Volume Tiers (`Parameter Configuration`)
Open the centralized Parameter Configuration worksheet and replace the illustrative defaults with your shop's verified economics:
- **Fixed Floor & Setup:** Minimum order charge (MOC) and base prepress/plate setup fee.
- **Variable Cost Drivers:** Area-based substrate cost coefficient, area elasticity parameter ($\alpha$), and production run-rate cost assumption.
- **Volume & Market Positioning:** Six ordered quantity-tier boundaries and discount rates, target competitive positioning factor ($k_c$), benchmark weights, variance tolerance, and currency symbol.

### Step 2: Enter Customer RFQ Dimensions & Quantity (`Quotation Calculator`)
Navigate to the front-end Quotation Calculator and enter the customer's specifications within the supported input ranges:
- **Label Width:** `0.5` to `24.0` inches
- **Label Height:** `0.5` to `12.0` inches
- **Order Quantity:** `1` to `1,000,000` labels

### Step 3: Review Quote Economics, Quantity Breaks & Competitor Context (`Quotation Calculator` & `Competitor Benchmark`)
Inspect the automatically calculated total order price, unit price per label, active discount tier, indicative pricing across adjacent quantity tiers, and side-by-side variance against comparable benchmark observations maintained in the Competitor Benchmark sheet.

### Step 4: Audit Boundary Continuity Before Releasing New Rate Cards (`Model Validation`)
Whenever substrate costs, press rates, or tier discounts change, inspect the Model Validation sheet to verify total-price monotonicity across tier boundaries, unit-price decay behavior, minimum-price constraints, and benchmark fit before quoting live orders.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified version of Steps 2–3 interactively in the [Interactive Browser Trial Experience](https://hyvoid.github.io/custom-label-pricing-calculator/). Editing shop cost parameters, maintaining your own competitor benchmark records, running the 36-case validation suite, and archiving reusable press profiles require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/whpeug?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind Parametric Custom Label Pricing (and 4 Costly Blind Spots)

> **Core Principle:** Commercial label pricing is a balancing act between **production cost mechanics**, **order-volume economics**, and **market positioning**. Separating engineering cost drivers, discrete discount tiers, competitive calibration, and boundary stress tests keeps every price change traceable and prevents silent margin erosion.

Print shops, converters, and packaging buyers routinely run into four structural blind spots when quoting custom labels from ad-hoc spreadsheets:

#### 1. The "Linear Area-Times-Quantity" Blind Spot
- **What happens in practice:** An estimator prices custom dimensions using a flat rate per square inch multiplied by quantity (`width * height * qty * rate`).
- **Why the common approach fails:** Short-run orders are dominated by fixed prepress, makeready, and plate setup charges rather than material consumption, while larger or odd-shaped labels interact non-linearly with web width, repeat length, and matrix waste.
- **The consequence:** Short runs lose money on unrecovered setup labor, while oversized labels are systematically mispriced relative to true press yield.
- **How this workbook addresses it:** The Pricing Engine separates fixed setup cost ($C_{\text{setup}}$), area-elastic material cost ($C_{\text{area}} = r_A \times A^{\alpha}$), and variable run cost ($C_{\text{run}}$) before applying volume adjustments.

#### 2. The "100 vs. 101 Labels" Tier-Boundary Reversal Blind Spot
- **What happens in practice:** A buyer requests quotes for `100` labels and `101` labels. Crossing the tier threshold triggers a steeper percentage discount across the entire order, making `101` labels cheaper in total dollars than `100` labels.
- **Why the common approach fails:** Discrete discount tables evaluated in isolation check unit-price drops without enforcing total-order continuity across adjacent quantities ($P_{\text{total}}(q+1) \ge P_{\text{total}}(q)$).
- **The consequence:** Formulas run with zero Excel errors while generating illogical quotes that erode margin and undermine buyer trust.
- **How this workbook addresses it:** The Pricing Engine applies boundary-protection logic alongside the Model Validation sheet to check adjacent quantities immediately below, at, and above every tier break.

#### 3. The "Blind Competitor Matching" Blind Spot
- **What happens in practice:** Inside sales prices orders "10% below an online label printer's website quote" without verifying substrate specs, setup floors, or internal press cost.
- **Why the common approach fails:** A competitor's public price does not reveal their press technology, batch gang-run economics, material stock, or shipping/service terms.
- **The consequence:** Matching non-comparable online quotes locks in negative margins on custom dies or low-volume specialty runs.
- **How this workbook addresses it:** The model builds an internal engineering-cost baseline first, applies a configurable competitive positioning factor ($k_c$) subject to minimum-price constraints, and logs comparable competitor specifications (width, height, quantity, date) transparently in the Competitor Benchmark sheet.

#### 4. The "Scattered Rate Card" Blind Spot
- **What happens in practice:** Substrate prices rise or management adjusts a discount tier, and estimators manually edit hard-coded multipliers across old quote files.
- **Why the common approach fails:** Duplicating cost rates and discount thresholds across multiple tabs guarantees version drift between sales reps and breaks traceability when margin targets miss.
- **The consequence:** Different estimators quote conflicting prices for the same specification, and pricing policy changes take hours to audit.
- **How this workbook addresses it:** The Parameter Configuration worksheet serves as a Single Source of Truth (SSOT) consumed dynamically by the Pricing Engine, Quotation Calculator, and Model Validation sheets.

### Why Understanding Parametric Label Pricing Is Easy — But Applying It Yourself Breaks Down

Individually, computing label area or applying a tier discount looks simple. Building and maintaining a dependable CPQ label workbook from scratch breaks down because six operational variables constantly interact:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Non-Linear Area Elasticity ($\alpha$)** | Hard-coded per-square-inch lookup tables break whenever customers request non-standard widths or heights between listed sizes. | Evaluates any width (`0.5"–24.0"`) and height (`0.5"–12.0"`) continuously using $C_{\text{area}} = r_A \times (W \times H)^{\alpha}$ driven from one parameter cell. |
| **Fixed Setup vs. Variable Run Amortization** | Mixing fixed setup fees with per-unit or per-1,000 run rates in a single rate cell underprices short runs and overprices 50,000-label runs. | Keeps $C_{\text{setup}}$, $C_{\text{area}}$, and $C_{\text{run}}$ explicit and distinct before computing total and per-unit quotes. |
| **6-Tier Discount Continuity** | Adjusting a single tier percentage manually creates hidden total-price drops at tier boundaries (`500` vs. `501`, `1,000` vs. `1,001`). | Pairs configurable 6-tier boundaries with boundary-protection logic and automated monotonicity checks in the Model Validation sheet. |
| **Minimum Order Charge vs. Positioning Factor** | Applying an aggressive competitive positioning factor ($k_c < 1.0$) on tiny quantities pushes modeled quotes below the shop's minimum order charge. | Enforces minimum-price constraints after tier and positioning adjustments so low-quantity quotes stay above the configured commercial floor. |
| **Competitor Spec Comparability** | Ad-hoc competitor quotes pasted into emails lose their dimensions, quantities, and observation dates, skewing price calibration. | Organizes market observations (e.g., Wizard Labels, Consolidated Label) systematically by width, height, quantity, and observed price inside the Competitor Benchmark sheet. |
| **Multi-Case Regression Testing** | Changing a substrate rate or elasticity exponent affects thousands of size-quantity combinations that are impossible to spot-check manually. | Runs structured boundary and scenario checks across 36 configured test cases inside the Model Validation sheet. |

### Everyday DIY Estimating Spreadsheets vs. This Workbook

An experienced estimator can quote custom labels in a manual sheet given enough time per RFQ. The practical difference is speed, boundary consistency, and auditability across an inside sales team:

| Real-World Challenge | Common DIY / Manual Estimating Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Quoting Custom Dimensions on Live Calls** | Manually tweaking square-inch multipliers per inquiry, causing inconsistent quotes across reps. | Calculates total price, unit price, active tier, and adjacent quantity breaks immediately from standardized width, height, and quantity inputs. |
| **Preventing Tier-Boundary Anomalies** | Tweaking discount percentages by hand and discovering reversed total prices only when a buyer points them out. | Tests boundary transitions automatically in the Model Validation sheet before revised rate cards go live. |
| **Separating Cost Logic from Competitive Positioning** | Blending cost estimates and "match competitor" discounts in one ad-hoc markup cell. | Keeps internal engineering cost, quantity-tier discount, competitive positioning factor, and minimum order floor distinct and inspectable. |
| **Prototyping Web-to-Print CPQ Logic** | Paying for custom e-commerce plugin development before validating pricing curves on edge cases. | Provides a transparent, formula-driven specification across micro-to-large dimensions and 1 to 1,000,000 labels—while leaving verified cost studies, press capacity checks, and final commercial sign-off under your team's control. |

---

## Who Uses It & Supported Scenarios

### Intended Users

- **Custom Label Manufacturers & Flexo/Digital Converters:** Standardize routine quoting across custom die sizes and run lengths without bottlenecking senior estimating engineers.
- **Print Shop Estimators & Inside Sales Teams:** Quote live customer RFQs rapidly while showing unit-price savings across six volume breaks to encourage larger orders.
- **Pricing Managers, Commercial Directors & Print Shop Owners:** Govern prepress setup fees, substrate cost rates, area elasticity, discount schedules, and competitive positioning from one centralized Excel file.
- **Packaging Procurement Specialists & Brand Buyers:** Run transparent should-cost benchmarks separating fixed setup fees from variable substrate and run costs when negotiating vendor quotes.
- **CPQ Analysts & Web-to-Print Developers:** Use the documented five-sheet model, elasticity equations, and 36-case validation structure as a pricing specification before implementing a web storefront calculator.

### Supported Scenarios

- **Short-Run Digital vs. High-Volume Flexo Calibration:** Saving separate local workbook copies calibrated with distinct setup fees and per-1,000 impression run rates for digital versus flexographic presses.
- **Web-to-Print Instant Quote Prototyping:** Stress-testing edge-case dimensions (`0.5" x 0.5"` micro-labels up to `24" x 12"` drum labels) and quantity breaks (`1` to `1,000,000`) prior to coding an online quoting engine.
- **Competitor Price Calibration:** Benchmarking internal cost curves against comparable recorded quotes from online label printers while maintaining minimum-order protection.

### Scope Boundaries & Limitations

This workbook is an **offline parametric cost-estimating and CPQ decision-support model** in Microsoft Excel. Out of the box, it is **not** intended as:
- A shop-floor ERP, press production scheduling system, or job-costing accounting ledger.
- A live competitor web scraper or real-time substrate MSI price feed (all cost assumptions and competitor quotes must be entered, verified, and refreshed by the operator).
- A substitute for press-specific engineering checks on specialty finishes, custom rotary dies, multi-SKU gang runs, or shipping/fulfillment terms unless explicitly incorporated into your calibrated parameters.
- **Concurrent Multi-User Editing Caution:** Because the front-end Quotation Calculator uses shared input cells, multiple reps editing the same file simultaneously will overwrite each other's inputs; use individual working copies or a controlled quoting process.
- **Excel Compatibility & Volume Limits:** Relies on modern Excel dynamic-array and lambda functions (`LET`, `LAMBDA`, `MAP`, `XLOOKUP`, `FILTER`, `VSTACK`, `TAKE`, `DROP`). Requires **Microsoft 365**, **Excel 2024**, or **Excel for the Web** (Excel 2016, Excel 2019, and perpetual Excel 2021 without `LAMBDA`/`MAP`/`VSTACK`/`TAKE`/`DROP` are not supported). Recommended dataset scale is within approximately **100,000 rows** in the pricing engine.

---

## Technical Details

<details>
<summary><strong>For technical reviewers, Excel practitioners, and CPQ collaborators</strong></summary>

### Workbook Architecture (5 Worksheets)

The workbook separates front-end quoting from centralized parameters, core calculations, benchmark data, and automated stress testing. *(Note: The worksheet reference table below lists both the implementation tab labels and their English functional names.)*

| Worksheet | Primary Responsibility | Primary Inputs | Main Outputs |
| :--- | :--- | :--- | :--- |
| `01_报价计算器` — Quotation Calculator | Front-end quotation workflow | Label width, height, and order quantity | Total price, unit price, applicable quantity tier, competitor comparison |
| `02_参数配置表` — Parameter Configuration | Single Source of Truth (SSOT) for pricing assumptions | Setup cost, MOC, area cost rate, area elasticity, run rate, 6 tier boundaries/discounts, competitive positioning factor, currency symbol | Shared named parameters consumed across pricing, quoting, and validation |
| `03_定价引擎` — Pricing Engine | Core staged calculation engine | Order specifications and centralized parameters | Engineering baseline cost, tier-adjusted price, calibrated price, boundary-protected final price |
| `04_竞品对标库` — Competitor Benchmark | Reference benchmark dataset | Recorded comparable prices (e.g., Wizard Labels, Consolidated Label) by width, height, and quantity | Market price variance comparisons and calibration references |
| `05_模型压力测试` — Model Validation | Boundary and consistency verification (36 test cases) | Test dimensions, quantities, tier boundaries, and configured assumptions | Indicators for total-price monotonicity, unit-price behavior, minimum-price floor, and benchmark fit |

### Calculation & Data Flow

```text
Parameter Configuration (SSOT)
          │
          ├───────────────┐
          ▼               ▼
Quotation Calculator   Pricing Engine ◄── Competitor Benchmark
          │               ▲
          └───────────────┘
                          │
                          ▼
                    Model Validation (36 Test Cases)
                          │
                          ▼
                 Review Before Quoting
```

The pricing calculation executes in five distinct stages:
1. **Engineering Baseline:** Combines fixed setup cost, area-elastic material cost, and variable run cost.
2. **Quantity-Tier Adjustment:** Applies the configured discount for the active quantity tier (1 of 6).
3. **Competitive Calibration:** Applies the target competitive positioning factor ($k_c$).
4. **Boundary & Floor Protection:** Compares the candidate price against the previous tier's boundary reference and minimum-order-charge constraint.
5. **Model Validation:** Audits monotonicity, unit-price decay, and benchmark fit prior to releasing quotes.

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/custom-label-pricing-calculator/`) implements a simplified browser walkthrough demonstrating how label dimensions, quantity tiers, and unit prices respond interactively. It does not replicate the five-worksheet Excel workbook, editable Parameter Configuration SSOT, maintained Competitor Benchmark library, 36-case Model Validation sheet, or local `.xlsx` archiving.

### Illustrative Example Scenario

*The following worked example illustrates the quotation flow (not verified live market quotes from Wizard Labels or Consolidated Label):*

| Input | Illustrative Value |
| :--- | ---: |
| Label Width ($W$) | `4` inches |
| Label Height ($H$) | `6` inches |
| Label Area ($A = W \times H$) | `24` $\text{in}^2$ |
| Order Quantity ($q$) | `2,500` labels |
| Target Competitive-Positioning Factor ($k_c$) | `0.90` |
| Quantity Tiers | 6 configured tiers |

The Pricing Engine maps the dimensions and quantity to the active volume tier, combines configured setup, area-elastic, and run-rate costs, applies the tier discount and `0.90` positioning factor, and checks boundary and minimum-charge constraints. The Quotation Calculator displays total price, per-label unit price, active tier, adjacent quantity-break unit prices (supporting upsell discussions to the next tier), and variance against comparable benchmark records.

### Formula Reference

The mathematical expressions below describe each calculation stage. Confirm exact cell references and rate bases (per-unit, per-area, per-1,000, or fixed) inside the delivered workbook before commercial use.

#### 1. Area-Based Cost & Dimensional Sensitivity

$$
A = W \times H, \qquad C_{\text{area}} = r_A \times A^{\alpha}
$$

- $A$: Label area in square inches ($\text{in}^2$), where $W$ is width (`0.5`–`24.0` in) and $H$ is height (`0.5`–`12.0` in).
- $r_A$: Configured area-cost coefficient.
- $\alpha$: Area elasticity parameter ($\alpha = 1$ represents linear area scaling; values $\ne 1$ capture non-linear size sensitivity).

#### 2. Engineering Cost Baseline

$$
C_{\text{base}} = C_{\text{setup}} + C_{\text{area}} + C_{\text{run}}
$$

- $C_{\text{setup}}$: Fixed prepress/plate setup cost.
- $C_{\text{area}}$: Dimension-sensitive material/substrate component.
- $C_{\text{run}}$: Production run-related cost under the workbook's configured rate convention.

#### 3. Quantity-Tier Discounting

$$
P_{\text{tier}} = P_{\text{base}} \times (1 - d_q)
$$

- $P_{\text{base}}$: Applicable pre-tier price basis.
- $d_q$: Configured discount rate for the active tier among six ordered quantity tiers.

#### 4. Competitive Positioning Calibration

$$
P_{\text{positioned}} = P_{\text{tier}} \times k_c
$$

- $k_c$: Target competitive positioning factor (e.g., $k_c = 0.90$ represents a $10\%$ reduction relative to $P_{\text{tier}}$; should never override cost-recovery or minimum-price requirements).

#### 5. Tier-Boundary Protection & Unit Price

$$
P_{\text{total}}(q + 1) \ge P_{\text{total}}(q), \qquad P_{\text{unit}} = \frac{P_{\text{total}}}{q}
$$

- Boundary protection checks candidate prices against prior-tier boundary references and minimum-order-charge floors so higher quantities do not trigger unintended total-price reversals.

### Validation Rules & 36 Stress-Test Cases

| Validation Area | What Is Checked | Expected Behavior | Action If Failed |
| :--- | :--- | :--- | :--- |
| **Dimension Limits** | Width (`0.5"–24.0"`) and height (`0.5"–12.0"`) | Accepted values stay within supported bounds | Correct input or review supported press range |
| **Quantity Limits** | Order quantity (`1` to `1,000,000`) | Maps cleanly to an active tier | Correct quantity or adjust tier boundaries |
| **Tier Configuration** | 6 tiers with valid, strictly ordered boundaries | Every valid quantity maps to exactly one tier | Fix missing, overlapping, or unordered limits |
| **Tier Discount Rates** | Numeric, commercially approved discount rates | Follows approved pricing policy | Review discount curve and re-run stress tests |
| **Total-Price Monotonicity** | Adjacent quantities across all tier boundaries | $P_{\text{total}}(q+1) \ge P_{\text{total}}(q)$ holds cleanly | Inspect tier discounts and boundary-protection logic |
| **Unit-Price Behavior** | Unit price progression across volume tiers | Consistent with setup absorption and volume strategy | Review setup allocation and tier discounts |
| **Cost Basis Integrity** | Setup, area, and run-rate unit conventions | Consistent units across all cost inputs | Correct mismatched per-unit / per-1k / fixed definitions |
| **Competitor Comparability** | Dimensions, quantities, specs, and observation dates | Benchmarks match comparable offers | Refresh or exclude non-comparable market records |
| **Minimum-Price Constraints** | Low quantities and aggressive positioning factors | Final quote stays at or above minimum floor | Review MOC floor and positioning bounds |
| **Formula & Stress-Test Pass** | All 36 configured scenarios after parameter edits | Dependent cells recalculate cleanly with no errors | Resolve formula errors or failed test cases prior to quoting |

### Pre-Use Calibration Checklist

Before quoting live customer orders with a newly calibrated workbook:
1. Open the file in **Microsoft 365**, **Excel 2024**, or **Excel for the Web** and confirm all dynamic-array and lambda formulas evaluate cleanly.
2. Test minimum (`0.5" x 0.5"`, `1` label) and maximum (`24" x 12"`, `1,000,000` labels) boundaries.
3. Test quantities immediately below, at, and above every one of the six tier boundaries.
4. Change a representative cost parameter in Parameter Configuration and confirm all dependent outputs refresh automatically.
5. Verify Competitor Benchmark records against current, spec-matched market quotes.
6. Inspect all 36 stress-test cases in Model Validation and confirm pass results.

### Software Compatibility & Migration Notes

- **Required Excel Version:** Uses native modern Excel functions including `LET`, `LAMBDA`, `MAP`, `XLOOKUP`, `FILTER`, `VSTACK`, `TAKE`, and `DROP`. Requires **Microsoft 365**, **Excel 2024**, or **Excel for the Web**. Legacy versions (Excel 2016, Excel 2019, and perpetual Excel 2021 without `LAMBDA`/`MAP`/`VSTACK`/`TAKE`/`DROP`) are not compatible.
- **VBA / Macros:** None required (`.xlsx` format).
- **Web-to-Print Migration:** The staged formula logic can serve as a documented specification for future Python, Node.js, or PHP quoting services; independently verify formula equivalence and boundary behavior before deploying to production.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Report a bug issue form](https://github.com/HyVoid/custom-label-pricing-calculator/issues/new?template=bug-report.yml) under this repository's **Issues** tab *(include the workbook version, your Excel version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, customer artwork, live client quotations, proprietary substrate or press costs, supplier agreements, competitor-confidential quotes, credentials, or screenshots containing sensitive commercial data in public GitHub issues or discussions. Use fictional dimensions, rates, and quantities. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Custom Printed Label Pricing Calculator Excel Workbook](https://theseusworkshop.com/l/whpeug?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If your label estimating workflow connects to broader wholesale pricing, pricing governance, manufacturing unit costs, or retail landed-cost audits, these adjacent tools cover related commercial decisions:

- **[B2B-Distribution-Pricing](https://github.com/HyVoid/B2B-Distribution-Pricing)** — Calculates SKU-level landed costs, cost-to-serve, and pocket-margin price waterfalls to evaluate cross-border wholesale profitability.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Governs pricing adjustments through configurable analytical guardrails that prevent unnecessary margin volatility.
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Allocates factory labor, utilities, overhead, and raw material costs to each SKU for unit-level manufacturing economics.
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Reconciles PO-estimated landed costs against actual freight, duties, FX, and retailer deductions to expose true SKU net margin.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [LICENSE](./LICENSE) file for the complete license terms. You are free to use, modify, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your quoting and pricing planning clearer, smoother, and more rewarding.
