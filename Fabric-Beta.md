If you are using Fabric Beta do distribute your beta builds this will help you to easily upload your builds from CI server. All you need to do is to enable it and specify which variants you want to upload.

## Example

```groovy
android {
    publish {
        enabled true
 
        fabric {
            upload true
            variants "release", "debug"
        }
    }
} 
```