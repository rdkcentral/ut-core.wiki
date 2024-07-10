## GitHub Issue Description Guidelines

### Core Principles:

1. **Problem-Focused:** Clearly articulate the problem or challenge the issue addresses. What's broken, missing, or needs improvement?
2. **Outcome-Oriented:** Describe the desired outcome or goal of the issue, not the specific solution. What change should the user or system experience after this issue is resolved?
3. **Clear Acceptance Criteria:** Define specific, measurable conditions that must be met for the issue to be considered complete. This helps ensure everyone understands what "done" looks like.
4. **Breakdown and Prioritize:** Break down complex issues into smaller, manageable tasks. Prioritize issues based on their impact and alignment with project goals.

### Template for GitHub Issue Descriptions:

```markdown
## Issue Title: <Concise title summarizing the problem>

### Description:

**Problem:** <Clearly state the problem or challenge this issue addresses.>
**Why it Matters:** <Explain why this issue is important to fix and its impact on users or the project.>
**Desired Outcome:** <Describe the specific change or improvement that should occur after this issue is resolved.>

### Acceptance Criteria:

* <Specific condition 1>
* <Specific condition 2>
* ...

### Additional Notes (Optional):

* <Contextual information, relevant links, screenshots, etc.>
```

### Example:

```markdown
## Issue Title: Slow Page Load Time on Product Details Page

### Description:

**Problem:** The product details page takes more than 5 seconds to load, leading to a poor user experience.
**Why it Matters:** Slow page load times cause frustration and increase bounce rates, impacting sales.
**Desired Outcome:** The product details page should load in under 2 seconds for 90% of users.

### Acceptance Criteria:

* Page load time is consistently under 2 seconds in various network conditions (3G, 4G, WiFi).
* No critical errors or warnings are reported in browser developer tools during page load.
* All product images and descriptions load completely.

### Additional Notes:

* Attach performance profile screenshots from different browsers.
* Link to relevant Google Analytics data showing bounce rate correlation.
```

### Key Tips:

* **Use clear and concise language.** Avoid jargon and technical terms that non-technical stakeholders may not understand.
* **Keep the description focused.** Stick to the core problem and desired outcome. Use separate issues for related but distinct tasks.
* **Involve stakeholders.** Encourage discussion and feedback on the issue description to ensure everyone is on the same page.

By following these guidelines, you'll create issue descriptions that are clear, actionable, and aligned with your project's goals.
