# Copilot Instructions

## Project Overview
A simple practice project demonstrating basic HTML/JavaScript arithmetic calculation functionality. The project contains a minimal calculator that computes `10 + 10` when triggered.

## Architecture & Structure
- **index.html**: Entry point with DOM elements (button, result paragraph) and inline JavaScript
- **index.js**: Contains simple console logging for initialization (`console.log(10 + 10)`)

The application uses a function-based approach where the `calcul()` function in the HTML script handles calculation logic.

## Key Patterns & Conventions

### JavaScript Patterns
- **DOM Manipulation**: Direct manipulation using `document.getElementById()` to update results
- **Event Handling**: Inline `onclick` attribute on HTML elements (note: modernize to event listeners when refactoring)
- **Calculation Logic**: Arithmetic operations performed directly in functions, no external libraries

### HTML Structure
- Proper DOCTYPE and meta tags for UTF-8 and viewport configuration
- Semantic use of heading (`<h1>`) and paragraph (`<p id="resultat">`) tags for content
- ID-based element targeting (`id="resultat"`) for JavaScript access

## Critical Patterns to Follow

1. **French Language Context**: The project contains French text ("Calcul 10 + 10", "Combien font"). Maintain consistency with user-facing text in French.

2. **Simple, Direct Implementation**: This is a learning/practice project—avoid over-engineering. Keep solutions straightforward and readable.

3. **Code Organization**: When expanding functionality, maintain the separation between HTML structure (index.html) and initialization logic (index.js).

## Recommendations for Enhancement

- Refactor inline JavaScript to external files with proper event listeners
- Remove duplicate DOCTYPE/meta declarations in index.html
- Add comments explaining the purpose of each function
- Consider parameterizing the calculation (move away from hardcoded `10 + 10`)
