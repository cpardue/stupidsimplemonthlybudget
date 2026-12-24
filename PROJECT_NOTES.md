# Stupid Simple Monthly Budget - Project Notes

## Live URLs
- **Production:** https://stupidsimplemonthlybudget.com (via GitHub Pages)
- **Repository:** https://github.com/cpardue/stupidsimplemonthlybudget
- **GitHub Pages source:** main branch, index.html

## Game Design
**Concept:** Minimalist incremental game about managing a monthly budget  
**Inspiration:** Universal Paperclips (decisionproblem.com/paperclips) - visual style and progression mechanics  
**Style:** Even more minimal than Paperclips - flat buttons, no gradients, pure rectangles with borders

### Visual Style
- White background, black text
- Flat white buttons with 1px black borders (no gradients, no shadows)
- 2px border on unlock buttons to make them stand out
- Helvetica Neue font family
- Clean expense list with subtle separators
- Text-heavy interface, no images or icons
- **Black console header** at top (monospace font, white on black, like Paperclips terminal)
- Three-column compact layout (275px left, 275px center, 320px right)

### Layout Structure
```
[Black Console Header - full width]
[Top Stats Bar - Monthly Income / $ Leftover]
[Three Columns:]
  LEFT:    Add/Edit Income | Add Expense | Add Stupid Expenses | Add Monthly Savings | Expenses List | Savings List | Current Savings display + button
  CENTER:  Budget Sandbox (planning section, PLANNED) + Enable Buttons (always at bottom)
  RIGHT:   Retirement Projection Engine (calculator form + result + line graph)
```

### Progression System (Complete)
1. **Start:** Only "Enable Budget" button visible (bottom center of center column)
2. **Click →** "Add Monthly Income" appears in left column
3. **Add income →** "Enable Expenses" button appears
4. **Click →** "Add Expense" becomes available with dropdown: Rent, Utilities, Cell
5. **Add all 3 initial types →** "Enable Internet Expense Type" button appears
6. **Click →** Internet appears in dropdown
7. **Add Internet →** "Enable Vehicular Expenses" button appears
8. **Click →** Car Loan, Car Insurance, Gas appear in dropdown
9. **Add all 3 car expenses →** Four Enable buttons appear (stacked):
   - Enable Adjust Expense
   - Enable Add Savings
   - Enable $ Leftover
   - Enable Add Stupid Expenses
10. **Add savings entries totaling > $25 →** "Enable Add/Edit Current Savings" button appears
11. **Add 3+ stupid expenses (any, even duplicates) →** "Enable Expense Categories" button appears
12. **Click Enable Expense Categories →** All non-Stupid expenses get "(Mandatory)" prefix prepended
13. **If user has added at least one of each currently unlocked expense type →** "Enable Custom Mandatory Expenses" button appears
14. **Click Enable Custom Mandatory Expenses →** "Add Expense" button becomes "Add Custom Expense", dropdown replaced with free-text input, custom expenses get "(Mandatory)" prefix
15. **Add 3 custom expenses + 5 stupid expenses →** "Enable Retirement Projection Engine" button appears
16. **Click Enable Retirement Projection Engine →** Calculator form appears in right column

### Features Implemented

#### Income Management
- Add/Edit Monthly Income button (always visible once budget enabled)
- Pre-fills with existing income when editing
- Displays in top stats bar

#### Expense Tracking
- Dropdown selector for expense types (progressively unlocked)
- Type dropdown on top, Amount field below
- Each expense has Edit button (when Adjust enabled) and Delete button (always present)
- Inline editing with Save/Cancel buttons
- Numeric-only input validation

#### Stupid Expenses
- Custom text input for type (alphanumeric + spaces, max 45 chars)
- Button positioned between Add Expense and Add Monthly Savings
- Entries prefixed with "(Stupid Expense)" in display
- Added to end of Expenses section (not Savings)
- Full edit/delete support

#### Expense Categories
- Unlocks when user adds 3+ stupid expenses (any types, even duplicates)
- When enabled: prepends "(Mandatory)" to all non-Stupid expenses retroactively
- Displays as "(Mandatory) Rent", "(Mandatory) Utilities", etc.

#### Custom Mandatory Expenses
- Unlocks when Expense Categories enabled AND user has added at least one of each currently unlocked expense type
- When enabled: "Add Expense" button text changes to "Add Custom Expense" with subtext "Track a custom monthly expense"
- Dropdown replaced with free-text input (alphanumeric + spaces, max 45 chars)
- Custom expenses get "(Mandatory)" prefix too
- If user deletes an expense after enabling, they must re-add it as a custom expense with their own name

#### Savings
- Separate "Add Monthly Savings" button with form
- Two types: **Savings deposit**, **Emergency Fund deposit** (renamed from "Savings"/"Emergency Fund")
- Stored in separate state.savings array
- Displayed in own section below Expenses
- Included in leftover calculation

#### Current Savings
- Unlocks when total of all Savings section entries exceeds $25
- Bold display: "Current Savings Amount: $X.XX" between Savings list and button
- Always shown once enabled, starts at $0
- Numeric-only text input (digits and decimal only)
- Single editable value — form always edits the one current savings number, never creates duplicates
- **Not subtracted** from $ Leftover (it's a balance, not a monthly outflow)

#### Retirement Projection Engine (NEW)
- Unlocks when user has added **3 custom expenses** (via custom form after Custom Mandatory enabled) **+ 5 stupid expenses**
- Calculator form with inputs: Current Age (default 25), Retirement Age (default 65), Current Balance ($0), Monthly Contribution ($0), Expected Annual Return (8%), Inflation Rate (4%)
- **Calculate** button triggers compound interest calculation
- **Output:** Projected Retirement Balance in **today's dollars** (inflation-adjusted) + line graph on canvas
- Graph shows nominal balance growth over time (years on X-axis, balance on Y-axis)
- Formula: monthly compound interest with contributions, then divided by inflation factor for real value

#### Adjust Expense
- When enabled, shows Edit button next to each expense/savings entry
- Inline editing mode with text input
- Enter to save, Escape to cancel
- Only accepts numeric characters

#### $ Leftover Calculator
- Auto-calculates: Income - Total Expenses - Total Savings
- Shows in top stats bar under Monthly Income
- Recalculates on every change (add/edit/delete)
- Can be negative if expenses exceed income

#### Delete Functionality
- Trash can icon (🗑) on every expense and savings entry
- Always visible from start (no unlock required)
- Confirmation dialog before deletion
- Red gradient styling to distinguish from Edit button

### Technical Details
- Single HTML file (index.html) - no dependencies
- Vanilla JavaScript, no frameworks
- Inline CSS and JS
- GitHub Pages deployment from main branch
- localStorage persistence for all game state
- State includes: budgetEnabled, expensesEnabled, internetEnabled, vehicularEnabled, adjustEnabled, savingsEnabled, leftoverEnabled, stupidExpensesEnabled, currentSavingsEnabled, currentSavings, expenseCategoriesEnabled, customMandatoryEnabled, retirementEnabled, income, expenses[], savings[], expenseTypes[], unlockedTypes Set

### Console Readout
- Black bar at top with monospace font
- Shows current action/status messages
- Pulsing cursor animation
- Grey "old" readout lines above current message

## PLANNED: Budget Sandbox (Center Column) — NOT YET IMPLEMENTED
**Decision:** The "Investment Engine" concept is scrapped. The center column becomes a planning/"what-if" section instead.

### Name
**Budget Sandbox** (chosen over alternatives like "What-If Planner", "Budget Simulator", "Fudge Factors")

### Purpose
An "If I change this... how would it look?" playground — lets the user tinker with numbers to figure out what expenses need to change in real life, without committing changes to the actual budget.

### Requirements (agreed 2026-12-24)
1. **Sliders** for adjusting expense/savings amounts
2. **Live projected leftover** — readout showing what leftover would be with sandbox changes applied
3. **Delete rules:**
   - Stupid expenses CAN be deleted from the sandbox (removes them entirely)
   - All other expenses can ONLY be slider-altered in the sandbox (no delete) — sandbox values are hypothetical, real budget untouched

### Open Design Questions (to confirm before building)
- Should there be a "Commit Changes" button to apply sandbox changes to the real budget? Or is it purely exploratory?
- Should there be a "Reset" button to snap sliders back to actual values?
- When should Budget Sandbox appear in the progression chain (which unlock gate)?
- Should income also have a slider, or only expenses/savings?

## Next Phases (Future Ideas)
- ~~Investment Engine functionality~~ (SCRAPPED — replaced by Budget Sandbox plan above)
- ~~Retirement Projection graph~~ (DONE — implemented as Retirement Projection Engine)
- Additional expense categories
- Budget goals/targets
- Historical tracking/charts
- Export/import data
- More unlock tiers and progression

---
*Last updated: December 24, 2026*