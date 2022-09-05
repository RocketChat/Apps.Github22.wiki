# Assign Issues and Sharing Issues from Rocket.Chat

- GitHub App allows users to fetch repository issues.
- Fetched Issues can be assigned from Rocket.Chat.
- Multiple issues can be shared in the channel at once.

# User Flow

## Assigning Issues

- Enter `/github issues`
- This triggers the `githubIssuesStarterModal`. After entering the repository name, the repository issues are fetched and displayed in `githubIssueListModal` using the `getRepositoryIssues` method from the `githubSDK`.
- Authorized users with push access to the repository will see `Assign` button along with the listed issue.
- Clicking on `Assign` will trigger the `addIssueAssigneeModal` using the `ExecuteBlockActionHandler`.
- `addIssueAssigneeModal` will have prepopulated input fields. 
- If assignees already exist on an issues, those assignees usernames will be prepopulated in `ISSUE_ASSIGNEE_INPUT` field.
- Existing assignees can be removed, edited or new assignees can be added to the issue. 
- Clicking assign will trigger the `ExecuteViewSubmitHandler`, which triggers `updateGithubIssues` method from `githubSDK` and updates the issues assignees.

![image](https://user-images.githubusercontent.com/70485812/188500697-44e32de8-29ec-434b-b2dd-72c3c220c79a.png)

## Sharing Issues

- In `githubIssueListModal` , users can `Add` issues to be shared and share multiple issues. 
- The issues are stored using `GithubRepoIssuesStorage`, which stores the repository issues as an array of `IGitHubIssue` inside `IGitHubIssueData`.
- Issues are stored in the Apps persistent storage in the form of Association Records.  
- The issue sharing feature works similar to [Search Result Sharing Feature](https://github.com/RocketChat/Apps.Github22/wiki/GitHub-Search#sharing-multiple-search-results).

![image](https://user-images.githubusercontent.com/70485812/188499988-1596a31b-f2ec-493d-b098-1c3d713d4f17.png)


