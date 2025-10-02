# Code Review Process & Expectations

Code reviews are a crucial part of our development workflow. They ensure code quality, knowledge sharing, and consistency across the project. Every pull request (PR) must go through review before being merged into `main`.

## Objectives of a Code Review

* **Find bugs early**: Spot mistakes before they reach production.
* **Ensure good design**: Confirm that the code follows proper design patterns and integrates well into the system.
* **Improve readability & maintainability**: Code should be easy to read, understand, and maintain in the long run.
* **Knowledge sharing**: Reviews help spread understanding of the codebase among all team members.
* **Encourage collaboration**: Feedback should be constructive, respectful, and focused on the code, not the author.

---

## Code Review Workflow

1. **Creating a Pull Request (PR)**

   * PRs should target the `main` branch unless otherwise specified.
   * Each PR should:

     * Have a **clear, descriptive title**.
     * Contain a **meaningful description** that explains *why* the change was made, not just *what* was changed.
     * Be focused on a single feature, bug fix, or improvement. Avoid mixing unrelated changes.
     * Be as small as reasonably possible. Smaller PRs are easier to review thoroughly.

2. **Review Assignment**

   * Each PR must be reviewed by **at least one teammate** before merging.
   * The Scrum Master ensures reviews are completed in a timely fashion to avoid blocking progress.

3. **Reviewer Responsibilities**

   * Read the entire code, not just the diff. Context matters.
   * Look at **both design and implementation**:

     * *Design*: Is the solution appropriate? Are design patterns used correctly?
     * *Implementation*: Is the code efficient, readable, and maintainable?
   * Check commit messages: they should be clear and informative. Together with the code, they must explain the change so that it is understandable months later.
   * Comment on:

     * Anything that looks incorrect or buggy.
     * Code that could be made clearer or more maintainable.
     * Style inconsistencies (only if significant).
   * Ask questions if something is unclear.
   * Leave **positive comments** as well, acknowledging good solutions or improvements.
   * Use prefixes for clarity:

     * **Important**: blocking issues that must be fixed before merging.
     * **Question**: something you don’t fully understand and want clarified.
     * **Nitpick**: minor, non-blocking improvement suggestions.

4. **Author Responsibilities**

   * Respond to comments in a timely manner.
   * Make changes where necessary and explain decisions when you disagree with a suggestion.
   * Resolve conversations once the reviewer’s concerns are addressed.

5. **Approval & Merge**

   * A PR can be merged once:

     * It has at least one approval from a teammate with write access.
     * Blocking issues raised in the review are resolved.
     * CI and Sonar Cloud tests pass.

   * For trivial fixes (e.g., typos, very small bug fixes), “LGTM” (Looks Good To Me) may be sufficient.
   * Larger changes should always involve a discussion or clarifications.

---

## Expectations for a Good Pull Request

A good PR should:

* Be **clear and self-contained**. Someone outside the team should be able to understand the change from the code + commit messages.
* Be **appropriately sized** (not too big, not too small). Large PRs should be split if possible.
* Contain **meaningful commit messages**, written in the conventional format (`type: short summary`).
* Include **tests** (when applicable) to validate new behavior.
* Pass all automated checks (CI, linter, etc.) unless explicitly explained (e.g., in the case of initial skeleton commits).
* Be written in **English**, as this is the lingua franca of software development.

---

## Examples

* ✅ Good PR:

  * *Title*: `feat: add user login screen with Google Sign-In`
  * *Description*: Explains the context, lists key changes, includes screenshots/tests if relevant.
  * Focused, readable, and with meaningful commits.

* ❌ Bad PR:

  * *Title*: `fix stuff`
  * No description.
  * Contains unrelated refactors, new features, and fixes all at once.

---

## Final Notes

* Code reviews are not just about criticism; they are opportunities to **learn from each other** and **improve the team’s overall quality**.
* Always be respectful and constructive in your feedback.
* Remember: *you are reviewing the code, not the coder.*

