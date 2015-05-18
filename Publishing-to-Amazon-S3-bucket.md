You can upload built apk to amazon s3 bucket. To do that you just need to enable it and specify which variants you want to upload. You should also configure [Amazon S3 bucket](https://github.com/blazsolar/soter/wiki/Amazon-S3-bucket) informations otherwise apk won't bee uploaded.

## Example
```groovy
soter {
    publish {
        amazon {
            upload true
            variants "release", "debug"
        }
    }
}
```

# Mapping file
If you are using proguard obfuscation you can also upload `mapping.txt` file alongside apk file. All you need to do is set `uploadMapping` to `true`.

```groovy
soter {
    publish {
        amazon {
            ...
            uploadMapping true
            ...
        }
    }
}
```