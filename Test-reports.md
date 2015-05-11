When running unit tests or device checks you can upload reports your reports. To do this you just have to enable this feature as shown below and configure remote to upload reports to. You can read more about remotes on [this](https://github.com/blazsolar/soter/wiki/Amazon-S3-bucket) page.

```groovy
soter {
    tests {
        uploadAndroidTestReports true
        uploadUnitTestReports true
    }
}
``` 