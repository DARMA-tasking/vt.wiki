DARMA\vt developers must submit a pull request (PR) to change code in the DAMRA repositories. The following describes the workflow for code development:

## Open an issue

An issue must be open before any work starts on DARMA. The issue might be a bug report or a task to implement a feature or enhance a feature. Please include details such as the motivation for a feature request or detailed information on how to reproduce a bug.

Once the issue is created, a unique number will be generated to refer to the issue. For example, an issue might be created with the number #123. In a PR or another issue, one may refer to that issue by typing `#123`, which will cause GitHub to automatically create a link to that issue.

## Create a branch labeled with the issue

Once an issue is open, developers should create a branch in the repository that corresponds with the aforementioned issue. The branch name follows the format of `<IssueNumber>-<short>-<description>`. For the previous example, the branch would be named: `123-new-feature`.

A branch in development may be pushed incrementally as develop commences to the GitHub repository and force-pushed (history rewritten) if appropriate for the work.

### Commit formatting

Every commit on the branch must follow a specified format for it to be acceptable to merge. The commit must start with an issue number so it can be referenced easily later on during bisection. Followed by the commit number, a developer can optionally provide a category tag followed by a colon that indicates which component or part of the code is being worked on. After this, a short message about the commit must be provided.

After the first line of the commit message that contains the issue number, optional tag, and short description, a long description may be provided that provides much more detail about the commit.

Here's a [reference](https://chris.beams.io/posts/git-commit/) that discusses commit message etiquette.

Example commit message:
```
#123: active: implement tags for message delivery

Implement two types of tags on the active message envelope that
can be used to control message delivery in the active messenger...
```

## Open a PR in draft mode

Once the new branch is in a state where it might be useful to get feedback, create a PR in "draft mode" that corresponds to the issue. Name the issue starting with the issue number, such as: "123 Implement new feature".

Opening a PR early can be useful to solicit feedback from other developers before the implementation is complete. Also, once a PR is open, the automatic CI testing will be applied to that branch as it gets updated.

## Move PR out of draft mode

Once the implementation is complete, take the PR out of draft mode. At this point, the developer should select reviewers for the code on the branch. GitHub will automatically suggest some reviewers depending on who has recently worked on that part of the code.

## Merging the PR

To merge the PR, there are several requirements enforced by GitHub.

1. At least one approving review must exist
2. All required tests must pass
    - The CI testing is extensive and covers many targets. All the targets marked "required" must pass before the PR can be merged
3. All required checks must pass
    - Three required formatting checks
        1. `git --check` must pass on all new commits
        2. The trailing whitespace checker must pass indicating that no new trailing space has been added
        3. The commit style will check that all commits messages conform to the required style