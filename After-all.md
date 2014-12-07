Sometimes you want to speed up your builds by running multiple parallel virtual machines. When doing this Travis does not provide any functionality that would execute your code when all the builds are done. Travis Android plugin adds this functionality. 

## Configuration
To do this Travis Android plugin uses [Travis API](http://docs.travis-ci.com/api/) to wait that all jobs are finished and get back their statuses. To do this you have to provide [Github token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) to that plugin can authenticate with Travis API.

```groovy
check {
    afterAll {
        ghToken "<github_token>"
    }
}
```

## Usage
To use it you first need to tell plugin weather current job was finished successfully or not, because status will not yet be available through the Travis API. You can do this by calling `success` task in `after_success` and `failed` task in `after_failure` state. After that you just need to call `ciDone` task that will wait for other jobs to finish. Below you can check full implementation. 

```yml
after_success:
    - ./gradlew success ciDone
after_failure:
    - ./gradlew failed ciDone
```