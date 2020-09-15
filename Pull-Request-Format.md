#### What does this PR do
- In this section, we specify in a simple and concise grammar what the PR actually does.

#### What are the tasks to be completed
- Here, we enumerate all or the most important steps to take in order to get the task completed

#### How can this be manually tested
- Basically what this section does is to give the tester or the reviewer an insight on how the functionality/feature can be tested

#### Any background context
- We give any specific/special information that is unique to this very PR, especially concerning the feature. E.g to test this feature, the docker container must be running on at least 3 elasticsearch nodes

#### Note
- Any other miscellaneous information can be conveyed here.

### Screenshot
- Provide a working screenshot of the feature/functionality.

### Issue ID
- The Jira issue id goes here

# Example

**What does this PR do**
- Setups up git pre-commit hooks
**Any background context**

**What are the tasks to be completed**
- [x] Install necessary packages including `husky` and `commitlint-cli`
- [x] Add lint-stages and husky configurations in `package.json`
- [x] Add `commitlint.config.js` file to hold pre-commit configurations

**How can this be manually tested**
- Make changes to the working directory
- Add changes to staging using `git add .` or `git add *`
- Then commit the change using `git commit -m . . .` command

**Any background context**
- This pre-commit hook runs all test on the project to ensure new features doesn't break existing ones
- It is important also to note that anyone implementing the testing functionality should replace the value of `test:commit` in the `package.json` script section with the appropriate test command

e.g
```
Replace "test:commit": "echo \"sample test\"" with "test:commit": "yarn test:unit --coverage",
```

#### Note
See [wiki](https://github.com/ajimae/engineering-playbook/wiki) for more details on git related conventions.

**Screenshot**
![image](https://user-images.githubusercontent.com/32770340/56856535-ca142d00-6954-11e9-9e67-d02b62ff6de3.png)


#### Issue ID
[#000000](http://link-to-jira-issue)