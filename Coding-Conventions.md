# Development requirements
Development must be `mobile first`.

## Test your code
As our codebase grows and evolves, we need to be sure that features are still working as expected, and that new code does not introduce any breaks in the code.

Our policy for unit tests is that they should have a minimum of 85% coverage.

We use `React Testing Library` with `jest` for our unit tests.

### Cypress
cypress is installed for implementing functional testing.

## Coding style conventions
- Make sure to code for both `mobile` and `desktop` devices.
- Please incorporate all standard styles outlined in the `app/[locale]/styleguide`
- Please use sass and CSS modules to scope the styles and prevent overriding of styles
- The app is using the `.editorconfig` file to maintain consistent formatting across the app.

## GitHub Branching Overview
The app uses the `main` branch and `development` branch to manage development work and ensure that the `main` branch always represents a stable version of the system.

**main**: the latest stable version
**development**: the latest bug fixes and enhancements. 

## PR reviews
Currently, when changes are being made, we branch off of the `development` branch. 

### Minimum criteria to qualify for PR reviews
When the following criteria is met, the changes can be submitted for PR review:
- **Manual testing** of changes must be conducted
- Please test for both `mobile` and `desktop` devices
- Changes must work on supported browsers
-- We support the following browsers: Chrome, Microsoft Edge, Safari and Firefox.
- The associated unit test, and all existing unit tests, must pass and have a minimum of 85% coverage
- Accessibility tests must be included in the unit tests
-- We are currently using `jest-axe` in our unit tests
-- **Use browser tools** like [Wave](https://wave.webaim.org/) to identify accessibility issues
-- Keyboard navigation of changes, and testing using a screen reader, like VoiceOver (on Macs) should be conducted
