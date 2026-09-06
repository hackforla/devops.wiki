Welcome to the DevOps wiki!

The DevOps Community of Practice (CoP) meets weekly — see [CoP Meetings](https://github.com/hackforla/devops/wiki/CoP-Meetings) for the time and which weeks we skip.

### How to participate
To get onto the calendar invites, follow the instructions on [CoP Meetings](https://github.com/hackforla/devops/wiki/CoP-Meetings).

### Joining the DevOps team

**You need to be a member of the DevOps team, with write access to the repository, before you can open a pull request we are able to accept.** Read this before you clone anything.

**Do not fork.** You clone the Hack for LA repository directly and push a branch to it. You do not make a copy under your own GitHub account and work there.

**Pull requests opened from a fork are closed automatically.** A bot closes them and leaves a comment explaining why. That is automation rather than a judgement on your work — but it does mean a fork costs you a round trip, so start in the right place.

**Why:** on [incubator](https://github.com/hackforla/incubator) and [devops-security](https://github.com/hackforla/devops-security), every pull request runs `terraform plan` against our AWS account so a reviewer can see what the change would do to live infrastructure. GitHub deliberately withholds repository secrets and the OIDC token from any workflow triggered by a fork, so a fork pull request produces no plan — and that plan comment is the entire review artifact. There would be nothing to review. We work the same way in all three repositories so there is one way of working.

**How you get access.** Write access is not something you request on its own; it comes with being part of the team. Say hello in the [#ops](https://hackforla.slack.com/archives/CV7QGL66B) Slack channel and start coming to the weekly [CoP meeting](https://github.com/hackforla/devops/wiki/CoP-Meetings). Once you are taking part, a [DevOps CoP Lead](https://github.com/hackforla/devops/wiki/Community#devops-community-of-practice-cop-leads) will add you, and write access comes with it.

- [Permission levels for Team Members](https://github.com/hackforla/devops/wiki/Permission-Levels-for-Team-Members) — what the access levels are, per repository
- [CONTRIBUTING.md](https://github.com/hackforla/devops/blob/master/CONTRIBUTING.md#do-not-fork-the-repository) — the full walkthrough: cloning, branching, and opening the pull request

### We use the following tools
- GitHub project boards 
  - [Project Management](https://github.com/orgs/hackforla/projects/73/views/1)
  - [Templates and Guides, DevOps tab](https://github.com/orgs/hackforla/projects/40/views/11)
  - [Open Roles](https://github.com/orgs/hackforla/projects/67/views/1)
- Weekly Community of Practice meetings 
- Slack channel [#ops](https://hackforla.slack.com/archives/CV7QGL66B)
- [DevOps CoP Roster](https://docs.google.com/spreadsheets/d/1j6l2cdyAEZ73NCXw0CwwMnh8tZda-oE7tu8usBwv4Bs?gid=2032152864)
- 1Password

#### Dedicated Hosting

### AWS
- [Billing alerting](https://github.com/hackforla/devops/wiki/AWS-Billing-Alerting) - where billing alerts live and why, current budgets and thresholds, who receives them, and what to do when one fires
- [Break-glass account guide](https://github.com/hackforla/devops/wiki/Break-glass-Account-Guide) - what a break-glass account is, when it should be used, and how to create one

## Assets to be reviewed
- [Assets to be reviewed](https://github.com/hackforla/devops/wiki/Assets-to-be-Reviewed)

### Related Repos & Wikis
- [DevOps-Security](https://github.com/hackforla/devops-security)
- [Incubator](https://github.com/hackforla/incubator/wiki)

# Decision Records
- [Decision Records](https://github.com/hackforla/devops/wiki/Decision-Records)