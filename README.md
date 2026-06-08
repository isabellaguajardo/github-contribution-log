# Contribution [#15535]: [Bug]: Medusa CLI outdated package 'pg-god'


**Contribution Number:** 1 
**Student:** Isabella Guajardo
**Issue:** https://github.com/medusajs/medusa/issues/15535
**Status:** Phase I Complete

---

## Why I Chose This Issue

  I chose this issue because it is well-scoped and clearly defined, making it a great starting point for contributing to a real-world open source project. The maintainer has already outlined exactly what needs to be done, removing the outdated pg-god dependency and replacing it with a direct PostgreSQL query using the pg library that is already available in the codebase. This gave me confidence that I could complete the fix without getting lost in an unfamiliar system.
  
  What I find most interesting about this issue is how it illustrates the way open source projects accumulate technical debt over time. pg-god has not been updated in roughly four years, yet it quietly remained in the codebase doing one small job - creating a database. This is a real, tangible example of cleaning that up, and I think there is something satisfying about replacing an abandoned dependency with a direct, well-understood solution. Beyond the technical fix itself, I hope to learn how a large open source project like Medusa is structured, how to navigate an unfamiliar codebase, and what the full contribution workflow looks like from forking to getting a PR merged. Medusa is a well-known commerce platform with an active maintainer community, so I also expect to get meaningful code review feedback, which is experience I wouldn't get from a class project.

---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
