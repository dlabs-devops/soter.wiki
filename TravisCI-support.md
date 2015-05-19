Sometimes you want to speed up your builds by running multiple parallel virtual machines. When doing this Travis does not provide any functionality that would execute your code when all the builds are done. Soter plugin adds this functionality. 

## Configuration
To do this Soter plugin uses [Travis API](http://docs.travis-ci.com/api/) to wait that all jobs are finished and get back their statuses. You have to provide [Github token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) so that Soter can authenticate with Travis API.

```groovy
soter {
    afterAll {
        ghToken "<github_token>"
    }
}
```

## Usage
To use it you first need to tell plugin whether current job was finished successfully or not, because status will not yet be available through the Travis API. You can do this by calling `thisSuccess` task in `after_success` and `thisFailed` task in `after_failure` state. After that you just need to call `afterAll` task that will determine if current job is lead one and if so it will wait for other jobs to finish. When done `afterAll` will store information about jobs so `complete` task can determine if it should run `success` or `failure` task at the end. Below you can check full implementation. 

```yml
after_success:
  - ./gradlew thisSuccess afterAll
after_failure:
  - ./gradlew thisFailed afterAll
after_script:
  - ./gradlew complete
```