# Dragon OS Core

Dragon OS Core is a small foundation repository for the Universal Dragon assistant-first operating layer concept.

It is not a full operating system yet.

It defines the core direction for a future control layer where the assistant becomes the main interface and normal apps stay underneath.

## Purpose

Dragon OS Core tracks the early architecture for:

- assistant-first mobile workflow
- safe launcher/control layer concepts
- system command planning
- approval-first automation
- backup and rollback discipline
- future robot/body/control integration

## Current Scope

Small foundation only.

No risky system control is implemented here.

## Core Rule

```text
doctor -> backup -> patch -> test -> approval -> deploy -> rollback ready
```

## Safety

- Android/Linux stays underneath
- No bypassing device security
- No hidden destructive automation
- No private keys in repo
- Aslam approval required for risky actions

## Status

Foundation initialized.
