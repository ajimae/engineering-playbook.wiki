All commits to be made in this repository must follow the below format - which is a slight variation of the [conventional commit format](https://www.conventionalcommits.org/en/v1.0.0)

```txt
<type>[scope]: <description>

[body]

[footer]
```

#### Below is a detailed explanation of each block above:

1. **fix**: a commit of the type `fix` patches a bug in your codebase (this correlates with `PATCH` in semantic versioning).

2. **feat**: a commit of the type `feat` introduces a new feature to the codebase (this correlates with `MINOR` in semantic versioning).

3. **BREAKING CHANGE**: a commit that has a footer `BREAKING CHANGE:`, or appends a `!` after the type/scope, introduces a breaking API change (correlating with [`MAJOR`](https://semver.org#summary) in semantic versioning). A BREAKING CHANGE can be part of commits of any type.

4. _types_ other than `fix:` and `feat:` are allowed, for example [`@commitlint/config-conventional`](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)(based on the the [`Angular convention`](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)) recommends `bug`, `build:`, `chore:`, `ci:`, `docs:`, `style:`, `refactor:`, `perf:`, `test:`, and `others`.

4. _footers_ other than `BREAKING CHANGE:` <description> may be provided and follow a convention similar to [`git trailer format`](https://git-scm.com/docs/git-interpret-trailers).

### Note:
For the full specification, checkout [`Conventional Commit Specification`](https://www.conventionalcommits.org/en/v1.0.0/#specification)

# Example

### Bug
```txt
fix(users): fix issues with user logout functionality

- remove redundant loop from util function

[#Finishes Y20C-11]
```
### Chore
```txt
chore(setup): project folder structure

- add all essential third-party dependencies e.g eslint 
- structure the folder to include all bare minimum files and directories
- configure all necessary git hooks, git conventions and enforce compliance using tools like husky
- setup github issue and pull request templates for the entire project

[#Finishes Y20C-11]
```

### Feature
```txt
feat(users): user signup functionality

- add functionality to receive user details payload
- add a function to send user details payload to the server side
- add functionality to redirect user to dashboard on successful signup

[#Finishes Y20C-11]
```

### Breaking Changes
```txt
**feat(users)!: user signup functionality**

- refactor the function responsible for receiving user details to include a mandatory confirm password field
- add a function to send user details payload to the server side
- add functionality to redirect user to dashboard on successful signup

[#Finishes Y20C-11]
```

### Note
Footers are usually [`git integration hooks`](https://githooks.com/#:~:text=Git%20hooks%20are%20scripts%20that,limited%20by%20a%20developer's%20imagination) that may or may not trigger an action. In this case we will be configuring the footer to change the state of the specified `Jira` issue from `IN PROGRESS` to `IN REVIEW`