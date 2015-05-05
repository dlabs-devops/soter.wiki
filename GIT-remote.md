Sometimes you want to push your code to another git repo. Soter plugin supports using username and password credentials. Popular git hosting services as Github or Bitbucket support pushing with token instead of username and password.

## Configuration
```groovy
soter {
    ...
    remote {
        pushToRemote true
        branch "<branch-to-push>"
        username "<username>"
        password "<password>"
    }
    ...
}
```
If `branch` property is not set plugin will push current branch to remote.

### Github
To push to Github you will have to generate token. You can do that in [Applications](https://github.com/settings/applications) menu under account settings. After that just set token as username as shown below.

```groovy
soter {
    ...
    remote {
        pushToRemote true
        remote "<bitbucket-repo>"
        username "<github-token>"
    }
    ...
}
```

### Bitbucket
To push to Bitbucket you have to generate a token. You can do that under "Api KEY" in the team's admin page on Bitbucket. Then just add it to configuration as shown below.

```groovy
soter {
    ...
    remote {
        pushToRemote true
        remote "<bitbucket-repo>"
        username "<bitbucket-token>"
        password "x-oauth-basic"
    }
    ...
}
```