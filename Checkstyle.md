> Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard. It automates the process of checking Java code to spare humans of this boring (but important) task. This makes it ideal for projects that want to enforce a coding standard.

With Soter you can easily add [Checkstyle](http://checkstyle.sourceforge.net/) functionality to your project. To configure it you just have to provide checkstyle rules file via `checkstyleRules` dependency and enable it via Soter DSL.

## Example

```groovy
dependencies {
    checkstyleRules file("...")
}

soter {
    checkstyle {
        enable true
    }
}
```

This will add `checkstyle` task to your project and will be run as dependency for `check` tasks. 

If you want to upload checkstyle reports when running `check` task you have to enable it separately.

```groovy
...
soter {
    checkstyle {
        enable true
        uploadReports true
    }
}
...
```