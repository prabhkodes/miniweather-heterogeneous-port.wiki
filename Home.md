# Project documentation
Numerical simulation of a 2D dynamical fluid flow in Fortran
@prabhkodes @formidablefrank @RaionG18 

## Milestones
- Understanding the source code
- Accept input parameters in command line
- Multithreading using OMP
- Distributed computation+multithreading using MPI+OMP
- Distributed computation+GPU offloading using MPI+ACC
- Parallel output file generation
- Documentation
- CMake build
- Containerization, automated testing and continuous integration

## Collaboration workflow
- Agile software development
  - code is always usable for every build
  - test-driven. tests fails first then make it pass (make test)
  - continuous integration. test before approving PRs (github actions)
  - code review and pair programming
- distributed source code management using Git in GitHub
  - deliver small, incremental and working builds when using [trunk-based development](https://trunkbaseddevelopment.com) is a common practice among [DevOps](https://www.atlassian.com/devops/what-is-devops) teams and part of the [DevOps lifecycle](https://www.atlassian.com/devops/what-is-devops/devops-best-practices). Developers create short-lived branches with a few small commits for easy and fast merging and integration.
  - switching between branches is easy
- GitHub Projects track task progress, issues, person assigned and associated pull requests
- GitHub Actions automates running test cases on fractional delta values and output files (continuous integration)
- GitHub Wiki contains knowledge base for easier understanding of the software and steps for collaboration

## Roles and development process
- project manager
  - prioritizes tasks based on risk, difficulty and prereqs
  - creates tasks, issues and person assigned
  - checks the branch for PR. review description, code changes and test results. *show example PR*
  - provide comments, test on local (if needed) then approves before merging to `dev`
  - for 'stable' builds we do another PR for merging `dev` to `master`
- developer
  - together with PM, decide on milestones, timeline and commitment on tasks
  - together with PM, assess tasks based on risk, difficulty and prereqs
  - branch out from `dev` to do a specific task. create PR. then branch out again from `dev` to do another specific task
  - usually we don't want to implement another feature/function on a single branch, supports modularity and incremental builds
  - branch naming convention: `feature/*` for implementing new features, `testing/*` for creating automated tests, `benchmark/*` for profiling and benchmarking, `hotfix/*` for urgent bug fixes *only*