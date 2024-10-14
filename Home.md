# **SpleetWaise**

[Link to User Stories](https://github.com/orgs/AY2425S1-CS2103-F13-1/projects/2/views/1)

## Target Users: 
> Tech-savvy students looking to track shared expenses and manage who owes what.

## Value Proposition
> SpleetWaise simplifies expense tracking for students, making it easy to split and manage shared costs. By offering a seamless solution to track who owes what, it eliminates the stress and confusion that often come with shared expenses, ensuring clarity and peace of mind for students who use SpleetWaise.

***

# Project Roles and Responsibilities:
* Team lead: Responsible for overall project coordination.
* Documentation (short for ‘in charge of documentation’): Responsible for the quality of various project documents.
* Testing: Ensures the testing of the project is done properly and on time.
* Code quality: Looks after code quality, ensures adherence to coding standards, etc.
* Deliverables and deadlines: Ensure project deliverables are done on time and in the right format.
* Integration: In charge of versioning of the code, maintaining the code repository, and integrating various parts of the software to create a whole.
* Scheduling and tracking: In charge of defining, assigning, and tracking project tasks.
* [Tool ABC] expert: e.g. IntelliJ expert, Git expert, etc. Helps other team members with matters related to the specific tool.
* In charge of [Component XYZ]: e.g. In charge of Model, UI, Storage, etc. Note that being in charge of a component doesn't mean you are the only one who should be modifying that component. Rather, you are the one who's expected to, know that component best, review changes done to that component in v1.5-v1.6, act as the gatekeeper of its quality, help others when they face difficulties while modifying that component etc.

## Team Structure - Egoless/Chief-Programmer
Given the nature of this project – a school project with relatively low stakes, short-lived, and small, we mostly follow an egoless team structure. However, we acknowledge the risk of the team falling apart due to the absence of an authority figure to manage the team and resolve conflicts; hence, a single authoritative figure, the chief programmer – Sean Lim Kai Xiang will make major decisions, e.g. system architecture.

In this structure, every team member assumes mostly equal responsibility and accountability. When any decision is required, consensus must be reached. This team structure is also known as a democratic team structure. This team structure usually finds a good solution to a relatively hard problem as all team members contribute ideas. When required to make major decisions, e.g. system architecture, the chief-programmer steps in.

***

# Git Workflow

This project uses the [Feature Branch Flow](https://nus-cs2103-ay2425s1.github.io/website/se-book-adapted/chapters/revisionControl.html#feature-branch-flow) with rules set to protect the `master` branch. PRs are mandatory and at least 1 member requires review.

> Feature branches are branches being used to develop an individual story. They should be named "
> {issue-number}-{summary}" where "{issue-number}" is the issue number corresponding to the feature you are implementing
> and "{summary}" is a brief summary of the feature `formatted-like-this`.