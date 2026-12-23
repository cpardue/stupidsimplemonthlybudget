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

### Progression System (Phase 1 - Complete)
1. Start: Only "Add Monthly Income" button visible
2. After income set → "Add Expense" button appears
3. Initial expense types: Rent, Utilities, Cell
4. Add all 3 initial types → "Internet" unlocks in dropdown
5. Add Internet → Car Loan, Car Insurance, Gas appear in dropdown
6. Add all 3 car expenses → Three new buttons appear:
   - Adjust Expense (makes expenses editable)
   - Add Savings (adds Savings + Emergency Fund types)
   - $ Leftover (calculates remaining funds)

### Features Implemented
- Monthly income display (top-left, fixed position)
- Expense tracking with type dropdown
- Adjust Expense mode (editable numeric inputs)
- Add Savings functionality
- $ Leftover calculation (shows top-left under income)
- localStorage persistence (saves automatically)

## Technical Details
- Single HTML file (index.html) - no dependencies
- Vanilla JavaScript, no frameworks
- Inline CSS and JS
- GitHub Pages deployment from main branch

## Next Phases
User will provide progression steps beyond Phase 1. Game is designed to keep progressing with new unlocks and features.

---
*Last updated: December 23, 2026*