# How are we DevOps and how are we not?

We have used CALMS as our guideline and have put our main focus on psychological safety.

## C: Culture

**Why we are DevOps:** We have been flexible with meetings and time and understanding of the different needs within the group. Cake and frequent physical meetings have created a sense of safety, and everyone has been able to ask questions. In our postmortems (including after our own DB incident) we all identify as Team Member 1, inspired by GitHub incident reports. This keeps our postmortems blameless, and we focus on what went wrong in the process.

## A: Automation

**Why we are DevOps:** The path from push to production is automated.

- CI: linter, Codacy and PR title check
- CD: Docker deployment and automatic versioning, so we can roll back
- DevSecOps: Docker Scout, Snyk and Fail2Ban

**Why we are not:** We have no tests in the pipeline.

## L: Lean

**Why we are DevOps:** We make our work visible with a PR template, GitHub Discussions and documentation in GitHub Project.

**Why we are not:** We only merge a feature branch when the whole feature is done, because we wanted another group member to review every PR, and many small PRs felt like a lot of work for a small group. This leads to large batches, so changes reach the rest of the group late. Here we could have been more DevOps, but we judge that the gain was not worth the time for a group of our size.

## M: Measuring

**Why we are DevOps:** We log searches and the number of results. This showed us what users are missing, so we are building a crawler that scrapes that information. We measure, learn and improve the product.

**Why we are not:** We do not monitor the system itself (for example response times and errors), so we only discover problems when someone notices them.

## S: Sharing

**Why we are DevOps:** We share knowledge in GitHub Discussions (open forum) and on Discord (internal).

**Why we are not:** A lot of our knowledge lives on our private Discord, which only the group can see, so we have not broken down knowledge silos between us and the rest of the organization.
