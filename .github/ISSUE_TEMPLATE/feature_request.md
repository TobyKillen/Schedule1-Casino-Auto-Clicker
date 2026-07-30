---
name: Feature request
title: "[Feature] "
description: Suggest an improvement or enhancement.
labels: enhancement
body:
  - type: textarea
    id: proposal
    attributes:
      label: Proposal
      description: Describe the feature you would like to see.
      placeholder: Explain the idea.
    validations:
      required: true
  - type: textarea
    id: rationale
    attributes:
      label: Why this would be useful
      description: Explain the benefit or use case.
      placeholder: Describe the value for users.
    validations:
      required: true
