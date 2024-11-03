# **SpleetWaise**

[Link to User Stories](https://github.com/orgs/AY2425S1-CS2103-F13-1/projects/2/views/1)

## Target Users: 
> Tech-savvy NUS students looking to track shared expenses and manage who owes what.

## Value Proposition
> SpleetWaise streamlines expense tracking for students, making it easy to record and monitor both personal and shared expenses. With features to keep track of balances with friends, it eliminates the confusion that often comes with managing shared costs, offering a clear, organized view of who has paid what. SpleetWaise provides students with a stress-free way to stay on top of their expenses and shared balances for peace of mind.

***

# Project Roles and Responsibilities:
* Team lead (Yang Zhi): Responsible for overall project coordination.
* Documentation (Yang Zhi): Responsible for the quality of various project documents.
* Scheduling and tracking (Yang Zhi): In charge of defining, assigning, and tracking project tasks.
* Deliverables and deadlines (Yang Zhi): Ensure project deliverables are done on time and in the right format.
* Code quality (Sean): Looks after code quality, ensures adherence to coding standards, etc.
* Integration (Qian Bo): In charge of versioning of the code, maintaining the code repository, and integrating various parts of the software to create a whole.
* Testing (Gavin): Ensures the testing of the project is done properly and on time.
* In charge of `Storage` (Qian Bo/Sean)
* In charge of `Logic` (Yi Heng)
* In charge of `UI` (Gavin)
* In charge of `Model` (Sean)

Note that being in charge of a component doesn't mean the members are the only ones who should be modifying that component. Rather, they are the ones who are expected to, know that component best, review changes done to that component in v1.5-v1.6, act as the gatekeeper of its quality, help others when they face difficulties while modifying that component etc.

## Team Structure - Egoless/Chief-Programmer
Given the nature of this project – a school project with relatively low stakes, short-lived, and small, we mostly follow an egoless team structure. However, we acknowledge the risk of the team falling apart due to the absence of an authority figure to manage the team and resolve conflicts; hence, a single authoritative figure, the chief programmer – Sean Lim Kai Xiang will make major decisions, e.g. system architecture.

In this structure, every team member assumes mostly equal responsibility and accountability. When any decision is required, consensus must be reached. This team structure is also known as a democratic team structure. This team structure usually finds a good solution to a relatively hard problem as all team members contribute ideas. When required to make major decisions, e.g. system architecture, the chief-programmer steps in.

***

# Git Workflow

This project uses the [Feature Branch Flow](https://nus-cs2103-ay2425s1.github.io/website/se-book-adapted/chapters/revisionControl.html#feature-branch-flow) with rules set to protect the `master` branch. PRs are mandatory and at least 1 member requires review.

> Feature branches are branches being used to develop an individual story. They should be named "
> {issue-number}-{summary}" where "{issue-number}" is the issue number corresponding to the feature you are implementing
> and "{summary}" is a brief summary of the feature `formatted-like-this`.