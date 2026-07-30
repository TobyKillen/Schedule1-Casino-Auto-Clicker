---
name: Bug report
title: "[Bug] "
description: Report a problem with the auto clicker.
labels: bug
body:
  - type: textarea
    id: description
    attributes:
      label: Description
      description: What happened and what did you expect to happen?
      placeholder: Describe the issue.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: List the steps to reproduce the issue.
      placeholder: 1. Start the app...
    validations:
      required: true
  - type: textarea
    id: environment
    attributes:
      label: Environment
      description: Include your Windows version and any relevant details.
      placeholder: Windows 11, Python 3.13, etc.
