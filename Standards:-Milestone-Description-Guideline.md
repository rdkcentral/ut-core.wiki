# GitHub Milestone Description Guideline

This guide exists to empower teams using GitHub to communicate project progress clearly and effectively.  By standardizing the way milestones are described, including the use of semantic versioning, it ensures that everyone involved (developers, project managers, stakeholders) has a shared understanding of the project's trajectory. This leads to better coordination, informed decision-making, and ultimately, a higher likelihood of successful project delivery.

## 1. **Title with Semantic Version Tag:**

   * Use a brief, action-oriented title that summarizes the milestone's core purpose.
   * **Include a semantic version tag at the beginning of the title.** This tag should follow the Major.Minor.Patch format (e.g., 1.2.0, 0.1.3).
### Examples: 

```yaml
1.0.0 - Initial Release
```

```yaml
0.3.1 - Beta Testing
```

```yaml
2.5.0 - Major Feature Upgrade.
```

## 2. **Contextual Summary (1-3 sentences):**

   * Explain the "why" behind the milestone. What overall goal does it serve within the project?
   * Briefly mention the target audience or impact area if relevant.

### Example: 

```yaml
## Summary

This milestone focuses on improving user retention by enhancing the onboarding experience for new customers.
```

## 3. **Key Deliverables (Bulleted List):**

   * List the 3-5 most significant features, functionalities, or outcomes that define the milestone's success.
   * Use `[ ]` - This allows in the github UI to click on tasks completed
   * Use clear, specific language that aligns with your project's terminology, this should be the title of your task
   * Optionally, link each deliverable to its corresponding GitHub issue or pull request (e.g., "Implement user profile customization (#123)").
   * This information (including links), can be mirrored in Project Management Tracking tools, e.g. Jira as User Stores.

### Example

```markdown
## Key Deliverables (Bulleted List):
  * [ ] Implement basic user authentication and authorization (#45)
  * [ ] Build core product functionality for content creation and sharing (#52)
  * [ ] Design and launch initial user interface (#68)
  * [ ] Set up analytics tracking for key user actions (#71)
```

## 4. **Success Metrics (Optional):**

   * If applicable, mention measurable targets that will indicate whether the milestone is achieved.
   * These could be quantitative (e.g., "Reduce user churn by 15%") or qualitative (e.g., "Positive feedback from beta testers").

### Example:

```markdown
## Success Metrics

 * At least 50 beta users actively using the platform
 * Positive feedback on core features from at least 75% of beta users
```

## 5. **Timeline or Due Date:**

   * Include a target completion date or a general timeframe if known.
   * This helps communicate expectations and urgency.
   * This should be reflected in the github meta data for the milestone.

### Example

```yaml
## Due Date (GitHub MetaData)

September 30, 2024
```

## 6. **Additional Notes (Optional):**

   * Briefly mention any dependencies on external factors, other teams, or specific technologies.
   * Highlight any known risks or challenges that might impact the milestone.

### Example

```markdown
## Additional Notes

  * Dependent on completion of API backend by the development team.
  * Potential risk: Limited resources for user testing and feedback collection.
```

### Why Semantic Versioning in Milestone Titles?

* **Clear Communication:**  It instantly signals the stage and scale of the release (major, minor, or patch).
* **Organized Tracking:** It makes it easy to track the evolution of your project through milestones.
* **Consistent Expectations:**  It sets clear expectations for what kind of changes users can anticipate. 

## 7. Template (Paste-able)

Below is the text that can be pasted in as a template.

### GitHub Metadata Fields

**Title:** <Semantic Version Tag> - <Milestone Title>\n
**Due date (optional):** dd/mm/yyyy\n
**Description:**\n

```markdown
## Summary

*Briefly describe the purpose of the milestone and its impact on the project.*

## Key Deliverables

* [ ] <Deliverable 1> (Issue/PR #)
* [ ] <Deliverable 2> (Issue/PR #)
* [ ] <Deliverable 3> (Issue/PR #)
* [ ] ...

## Success Metrics (Optional)

* <Metric 1>
* <Metric 2>
* ...

## Additional Notes (Optional)

* <Dependencies, Risks, Challenges>
```

## Example populated template

### Github Fields

**Title:** 1.0.0 - Initial Release\n
**Due date (optional):** 30/10/2024\n 
**Description:**\n

```markdown
### Summary

This milestone marks the official launch of our product, introducing core features and functionality to the market. 

### Key Deliverables

* [ ] Implement basic user authentication and authorization (#45)
* [ ] Build core product functionality for content creation and sharing (#52)
* [ ] Design and launch initial user interface (#68)
* [ ] Set up analytics tracking for key user actions (#71)

### Success Metrics:(Optional)

* At least 50 beta users actively using the platform
* Positive feedback on core features from at least 75% of beta users

### Additional Notes:(Optional)

* Dependent on completion of API backend by the development team.
* Potential risk: Limited resources for user testing and feedback collection.
```

Remember, you can always customize this template further to suit your team's specific needs and workflow.
