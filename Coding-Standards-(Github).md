## General

I want to stress the importance of documentation. Repositories should have README's (feel free to use the (generator)[https://github.com/trilogy-project-group-blackwell/readme-generator]), issues and PR's (ideally with templates), and be tracked on a project board. This is much more representative of what working for a company could/should look like. We should also be considering documentation along the lines of real docs and examples. If we build an API we should look into things like swagger and postman collections; we should document a decision between REST and graphQL (or a combination, or SOAP if we want to learn more). We should also look into things like styleguidist, docz, storybook (some of those could be primarily react focused).

## Branches

I am suggesting a minimum of 3 environments for any application we want to produce.

- A `main` branch (production) that is tested, released and live.
- A `uat` branch (testing) that has data that will match production quality data.
- A `dev` branch (development) that will have optimistic data that meets designs.

## Pull Requests (PR's)

Usually the barest minimum is requiring some sort of code review from a peer or senior. Often a branch will be protected and will not accept push commands from local git repositories. Pull Requests can also be configured to be disabled until a minimum number of approvals are met or certain CI/CD check is met.

Initially, `main` branches are set to require 1 approval before being merged. I think it would be really cool and representative to set up a CI/CD process on `uat` and `main` branches along with approval requirements on all 3 branches.

### Squash Merge

Something I think worth considering is to squash merge feature branches in the development branch and to squash merge development releases into uat/main. A squash merge squashes or joins all previous commits (since last branching) into a single commit before merging. This will allow feature commits to be more identifiable and release commits cleaner.

## Issues

General work and any PR's should be related to an issue. There should be a need and reason for every contribution. We should set up and use good labeling for our issues so we know how each issue is categorized. Issues should be tied to project boards and typically only be closed by a related PR.

## Templates

For a consistent workflow, we should look into setting up templates for both Issues and PR's. At a minimum both of these templates should have titles and descriptions. Bugs should have reproduction steps and expected behavior. PR's should have task lists for things like Maintains Coverage/All Code Tested and Builds Correctly as well as a task list for a reviewer.
