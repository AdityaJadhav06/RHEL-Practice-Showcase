# RHEL Practice Lab

**A browser-based workspace for timed Linux administration practice.**

[Visit the live site](https://rhel-practice.pages.dev/) · Registered access required

I built Practice Lab to solve a problem with distributing practice exams as files. Once a file is downloaded, the instructor cannot update that copy or expire access. A hosted workspace lets learners return to their progress while instructors manage access and revise material in one place.

## Product tour

Both previews use the dashboard components in an isolated demo with simplified navigation. All accounts, dates, events and totals are fictional. The demo has no connection to student records or course material.

### Managing access · Obsidian

An instructor handling a sign-in issue can find a pass by email, check its expiry and see whether a browser is linked. The directory shows six accounts at a time so the action stays next to the right account.

![Dark dashboard showing pass status and browser links for numbered demo accounts](images/dashboard.png)

### Investigating sign-ins · Arctic

The activity view uses the same layout. Filters narrow the log by event, browser and time period. Summary counts follow the filters, so an instructor can see how many accounts a group of blocked attempts affects.

![Light activity dashboard showing fictional sign-ins with no IP addresses](images/activity.png)

## How it works

| Layer | Responsibility |
| --- | --- |
| React, TypeScript and Vite | Timed practice, question flags, progress tracking and four reading themes |
| Firebase Authentication | Google sign-in and identity tokens |
| Cloudflare Pages Functions | Verify identity, check permissions and enforce pass expiry and browser binding |
| Cloudflare D1 | Store access grants, progress, content revisions and activity records |

### Engineering decisions

- **Separate identity from access.** A Google sign-in establishes identity. The server checks the pass and linked browser before returning restricted material. The default pass lasts 75 days.
- **Make recovery possible.** An administrator can reset a browser link when a learner changes devices. Browser binding discourages casual sharing but cannot prevent screen capture.
- **Keep long logs usable.** Server-side filtering and pagination let owners search beyond the latest entries. Repeated events are grouped over 15 minutes.
- **Test the boundaries.** The private project includes 78 automated checks covering access and content behavior, including denied actions and activity searches.

This public portfolio contains only this overview and two demo images. The application source and course materials remain private.
