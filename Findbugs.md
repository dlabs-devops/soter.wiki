> FindBugs is a defect detection tool for Java that uses static analysis to look for more than 200 bug patterns, such as null pointer dereferences, infinite recursive loops, bad uses of the Java libraries and deadlocks. FindBugs can identify hundreds of serious defects in large applications (typically about 1 defect per 1000-2000 lines of non-commenting source statements). FindBugs is open source, and has been downloaded more than 230,000 times, and is used by many major companies and financial institutions.

With Soter you can easily add findbugs functionality to your android project. You just need to enable id in soter DSL and add dependency to findbugs rules. 

# Configuration

```groovy
dependencies {
    findbugsRules files(...)
}

soter {
    findbugs {
        enabled true
    }
}
```

This will add `findbugs` task to your project. If you want to upload reports when running `check` task you can do that via DSL. Also you can specify findbugs report level. For more detail see [findbugs documentation](http://findbugs.sourceforge.net/manual/anttask.html#d0e1367).

```groovy
soter {
    findbugs {
        enabled true|false
        uploadReports true|false
        reportLevel "low"|"medium"|"high"
    }
}
```

