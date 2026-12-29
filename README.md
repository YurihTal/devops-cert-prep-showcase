# DevOps Cert Prep

**Study app for AWS, Kubernetes and Terraform exams, with auto-graded labs on real clusters.**

[Portfolio](https://yurihtal.github.io/#software) · [LinkedIn](https://www.linkedin.com/in/yurihlebanja/) · [Book a live demo](https://calendly.com/yurihlebanja/quickchat)

![DevOps Cert Prep dashboard: course progress for each certification and readiness by exam domain.](screenshots/cover.jpg)

> The source code is private. This repository shows what DevOps Cert Prep looks like and how it is built.
> Screenshots use a sample learner.

**Status:** In development, with a v0.1.0 tag. The study engine, mock exams and labs are built; the v1.0 release checks are open.

## Highlights

- **Six certification exams:** AWS Solutions Architect, CloudOps and DevOps Professional, CKAD, CKA and Terraform, scored against the official exam guides
- **Auto-graded labs:** 86 scenarios on real tools: kind clusters, Multipass VMs and LocalStack
- **Spaced repetition:** FSRS scheduling over 2,700+ flashcards, questions, scenarios and command drills
- **Mock exams:** timed and scored by domain, including performance-based Kubernetes exams
- **CI/CD:** GitHub Actions runs linting, type checks, tests and content validation

## Screens

| | |
|---|---|
| **Dashboard** | **Practice question** |
| ![Course progress and readiness by exam domain for each certification](screenshots/dashboard.jpg) | ![An AWS multiple-choice question with a confidence rating](screenshots/practice-question.jpg) |
| **Labs** | **Mock exams** |
| ![Hands-on Kubernetes exercises with time and difficulty](screenshots/labs.jpg) | ![Timed mock exams for AWS, CKAD, CKA and Terraform](screenshots/mock-exams.jpg) |
| **Today** |  |
| ![The daily review queue](screenshots/today.jpg) |  |

## How it is built

```
Desktop window   Electron · React · TypeScript · xterm terminal
      │  local HTTP API · per-launch token
Study engine     FSRS scheduling · mock exams · readiness by exam domain · SQLite
Lab runner       kind (Kubernetes) · Multipass VMs · LocalStack (AWS) · automatic grading
Content          versioned files · schema validation · compiled at build
```

## About

Built by **Yuri Hlebanja**, Toronto.

© Yuri Hlebanja. All rights reserved.
