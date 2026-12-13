# Datheon UI/UX Design Internship

UI/UX design deliverables and Figma files created for the Datheon UI/UX Design Internship by **Avarnika K C**.

---

## Repository Structure & Deliverables

### Task 1: Fintech Mobile Wallet App (`Task-01-Fintech-Wallet-App`)

- **Status:** Completed — built 3 mobile screens (`390 × 844`) with `8px` corner radius, **Plus Jakarta Sans** typography, and an interactive prototype flow (`Flow 1`).
- **Figma Link:** [Open Task-01-Fintech-Wallet-App in Figma](https://www.figma.com/design/xlkortZD58ymOuBTyraILr/Task-01-Fintech-Wallet-App?node-id=8-72&t=jLcn0T0qSMcGX1VR-1)

#### Screens

| `01 - Wallet Home` | `02 - Send Money` | `03 - Payment Success` |
| :---: | :---: | :---: |
| ![01 - Wallet Home](screens/01%20-%20Wallet%20Home.png) | ![02 - Send Money](screens/02%20-%20Send%20Money.png) | ![03 - Payment Success](screens/03%20-%20Payment%20Success.png) |

#### Screen Breakdown & Prototype Flow (`Flow 1`)

1. **`01 - Wallet Home` (`390 × 844`)**
   - **Total Balance** summary card (`₹18,450.00`) with `8px` corner radius.
   - **Send** and **Add Money** action buttons (`171 × 44`, `8px` corner radius).
   - **Recent Activity** list showing `Coffee Shop` (`-₹250.00`) and `Grocery Store` (`-₹1,120.00`).
2. **`02 - Send Money` (`390 × 844`)**
   - Duplicated from `01 - Wallet Home` for visual consistency.
   - Includes recipient label (`Send to: Coffee Shop`), amount input (`358 × 48`, `8px` corner radius), and **Continue** button (`358 × 48`, `8px` corner radius).
3. **`03 - Payment Success` (`390 × 844`)**
   - Displays transaction confirmation (`Payment Sent to Coffee Shop`) and a **Back to Wallet** button (`358 × 48`, `8px` corner radius).
4. **Interactive Prototype (`Flow 1`)**
   - **Send** (`01 - Wallet Home`) → *On tap: Navigate to* `02 - Send Money`
   - **Continue** (`02 - Send Money`) → *On tap: Navigate to* `03 - Payment Success`
   - **Back to Wallet** (`03 - Payment Success`) → *On tap: Navigate to* `01 - Wallet Home`

---

### Task 2: Design System (`Task-02-Design-System`)

- **Design Standards:** **Plus Jakarta Sans** typography, `8px` corner radius, Auto Layout spacing/alignment, and reusable component variants.
- **Design Tokens:**
  - **7 Saved Color Styles:** `Brand/Primary`, `Surface/Card`, `Text/Secondary`, `Status/Error`, and 3 supporting tokens.
  - **4 Typography Styles:** `Heading 1`, `Heading 2`, `Body text`, and `Caption label`.
- **Component Sets:**
  - **Button:** `Default`, `Hover`, and `Disabled` states.
  - **Text Input:** `320 × 44` with `12px` horizontal padding across `Default`, `Focused` (`2px` `Brand/Primary` stroke), and `Error` (`2px` `Status/Error` stroke) states.
- **Figma Link:** [Open Task-02-Design-System in Figma](https://www.figma.com/design/SIJHyMYU4DxfLpgKDFSC9C/Task-02-Design-System?node-id=5-2&t=yK5aTY0Xkx0p6kbG-1)

---

## Tools Used

- **Figma:** Component sets, variants, Auto Layout, color & typography styles, and interactive prototyping.
- **GitHub:** Documentation, visual assets, and submission tracking.

---

## Repository File Layout

```text
Datheon_UIUX_Internship/
├── screens/
│   ├── 01 - Wallet Home.png
│   ├── 02 - Send Money.png
│   └── 03 - Payment Success.png
└── README

           Author
               Avarnika K C
               GitHub: @avarnikakc-design
