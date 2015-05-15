To send reports to Amazon S3 bucket you have to configure it. All you have to do is provide S3 bucket key, secret and bucket name. You should also specify path inside the bucket. You should be careful to specify such a path that it will be unique for every Travis build. `TRAVIS_BUILD_NUMBER` env variable is a good place to start. You can also enable or disable all amazon s3 uploads just by enabling or disabling this configuration.

## Example

```groovy
soter {
    amazon {
        enabled System.getenv("TRAVIS") == "true"
        accessKey amazonAccessKey
        secretKey amazonSecretKey
        bucket "wandera-v4-dev"
        path "android/" + System.getenv("TRAVIS_BRANCH") + 
                "/" + android.defaultConfig.versionName + "/" + new Date().format("yyyy-MM-dd") +
                "/Build_" + System.getenv("TRAVIS_BUILD_NUMBER") + "_" + gitSha + "/"
    }
}
```