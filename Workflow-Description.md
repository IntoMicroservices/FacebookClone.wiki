# Workflow Description
Here is the description of the whole process of introducing a change into this repository!
## Summary
1. Update task on [Trello](https://trello.com/b/4tpWIXiP/intomicroservices)
2. Check documentation
3. Create branch
4. Develop
5. Create RP and wait for reviews
6. Merge PR


## Trello management

## Documentation

## Branching strategy
### Branch naming
Branch should start with task type (feature / bug etc.) and contain issue number with prefix and
short title or description.
Example:
feature/&lt;PROJECT_PREFIX&gt;-123-task-title

### Commits description
Commit messages should start with prefix and task number as well.

### Stories and tasks
If there is a story which contains multiple tasks should be created main story branch and separate
branches for every tasks.
Example:
Story (PROJECT-42) contains tasks:
 Task A (PROJECT-43)
 Task B (PROJECT-44)
 Task C (PROJECT-45)
Story branch task PROJECT-42 in this case should be created from current most up to date branch
(master or develop) and task branches should be created from the story branch.
All finished tasks should be merged to main story branch.
Example:
PROJECT-43 merged to PROJECT-42
Before merging task branches to main story branch we should be sure that our branch is up to date
with the target branch.

### Merge request
Every merge to parent branch (both task to story, story to develop, develop to master etc.) should
be done using merge request functionality (pull request) and be accepted by at least one reviewer.
### Merging
When there is a need to pull changes from master, it should be done fist to parent branch.
Example: Develop &lt;- PROJECT-42 &lt;- PROJECT-43
Skipping parent branch should be avoided:
Example: Develop &lt;- PROJECT-43

## Coding rules