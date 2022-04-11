# Index
* Philosophy
* Guidelines
* Workflows

***

# Philosophy
We are an open source repository. Our main goal is to provide with accessible education, and improve the current model of online teaching with a decentralized platform that enhances the learning process trough a reward system and community collaboration

***

# Guidelines
## Branching Strategy
Our branching strategy will be a mixed out of [Git Flow](atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) strategy and also [Trunk Based Development](atlassian.com/continuous-delivery/continuous-integration/trunk-based-development). 
We plan to achieve an agile development status, without sacrificing the need for extensive testing and security that blockchain development demands.
### Branches Structure
* **main**: Production-ready releases for deployment on mainnet. This branch will work based on tags, which is going to be the history out of all the releases starting from 0.1.x. The frequency of merge might be quite often, but less frequent than “dev”.
* **dev**: Will target the testing side and would have the means for deployments on testnets, will also aggregate any feature ready for launch before being merged to “main”. This branch is expecting continuous merges and pull requests.
* **feature/_name_**: Temporal branches based on current features being developed, there can be as many as needed. It might be merged with dev only if the user story is fully satisfied, this makes it possible to retake a branch name if a new requirement explicitly calls for this module/feature.
* **bugs/_name_**: As “feature” branches, these will be temporal branches, but are expected to be immediately merged to dev once the bug is considered to be resolved, if necessary one new branch can be reactivated, and its purposes are to allow for continuous development and deployment. NOTE: Features can also have their own bug branches while in development phases.
* **tbd/_name_**: For long term ideas that won’t have any priority. These branches can later be transferred to newly fresh features once PO and PM have accepted the proposition, and also might be subject to long term development cycles, thus this one isn't expected to be constantly merged with dev.
* **release/_major\_version_**: Off-branching from “main”, once a milestone is achieved there might be a need to refresh main while keeping a separate history of past releases histories.
* **wip_ContributorInitials/_name_**: For the progress on individual contributors working on another branch while they haven’t fully completed their responsibilities and/or dependencies for the respective target branch.

## Commits
Our commits should be simple but descriptive enough for any contributor to be able to catch up with the state of the repository and keep track of changes. For this we are going to adopt the two following approaches:
### Basic Approach
**[Type]: brief description**     

`>>> git commit -m <text>`

__This style should be use when the change is explanatory enough by itself and doesn't represent any major change in the codebase. We don't encourage the use of this approach unless the second approach is excessive for the change incorporated in the commit.__
### Detailed Commit Approach
**[Type]: title + more details**    

`>>> git commit -m <first> -m <second>`

### Commit Types
1. **feat**: A new feature is introduced with the changes. Understanding “feature” as an addition to the actual logic of the competent module.
2. **fix**: A bug has been solved. Apply to any code component.
3. **chore**: New small implementations for auxiliary modules that don't classify as “feat” type. Or changes in the repository composition.
4. **ops**: For committing non _src_ neither _tests_ modules, like CI/CD or setup modules.
5. **refactor**: For changes and improvement on the codebase that doesn’t add up to a feature and neither were considered a bug.
6. **docs**: Any updates of documentation. From wiki to tutorials and also inside the actual code.
7. **style**: Minimal typo corrections like white-spaces or misspellings.
8. **test**: Anything related with tests of main components, either correction or additions.
9. **WIP**: Work In Progress, for updates of a developer either looking to temporarily save some half-work feature, or looking to share a piece of code with the organization that might be helpful under certain circumstances.

### Additional Practices
* Use imperative mood in the subject line. Example – Add fix for dark mode toggle state
* Limit the scope of each commit to only one of the types and one component at a time
* Don't commit half-done work, and only commit code competent to that commit
* Test your code before you commit, and be compliant with any framework of testing used for the project
* Don't alter published history, instead fix it using a new commit if necessary

### Further Reading Resources
* https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/
* https://bluecollardev.io/7-best-practices-for-git-commits
* https://gist.github.com/luismts/495d982e8c5b1a0ced4a57cf3d93cf60
* https://deepsource.io/blog/git-best-practices/

## Pull Requests
We want to reduce at the minimum the burden of developers and reviewers. So we plan to make use of PR on an austerely fashion, only when a merge is necessary and make the most out of our testing workflows, CI pipelines and the trust we have in our contributors. But when we might have to create a PR adhere to the following points:

### PR Necessary Components
1. **Title**: One line contextualizing the content behind the PR.
2. **Author, Reviewer _(optional)_, and/or Team _(optional)_**: Provide who were the contributors involved with the PR, and who might be responsible in case of any other bug or questions.
3. **Description**: Deep-dive into the main changes concerning the PR.
4. **Modules/tests involved**: In case the PR affects more than one file or implicates any testing pipeline, you can enumerate the specifics that should be taken into account for reviewing and evaluation.
5. **Reasoning**: Try to provide insights on why this PR was originated, either to fix some bug, or if it was needed to improve the quality of the codebase.
6. **Comments & Notes** _(optional)__: Any additional fact that the team and contributors should know about when dealing with the PR.
 
### Additional Practices
* Be clear and consistent. Try to be as detailed as needed but don’t overwhelm the readers.
* Test your changes before submissions, so that you minimize the risks of crashing something when merging.
* Follow any other typing suggestion according to the best practices of your language, and don’t forget to document as best as possible all your code and changes.
* Attach anything that might contribute to the understanding of the PR. Called it documents, links or even tags that might clarify any doubts that contributors and users could have beforehand.
* Keep up to date with any feedback or comments inside the PR.

### Further Reading Resources
* https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request/
* https://developers.google.com/blockly/guides/modify/contribute/write_a_good_pr
* https://www.freecodecamp.org/news/how-to-write-a-pull-request-description/

__For real examples refer to the PR from Ayllu Core Blockchain Team__
