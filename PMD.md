> PMD is a source code analyzer. It finds common programming flaws like unused variables, empty catch blocks, unnecessary object creation, and so forth.

Soter also adds support for PMD checks. To configure it you just need to add configuration file to `pmdRules` to project dependencies.

## Configuration

```groovy
dependencies {
    pmdRules file(...)
}

soter {
    pmd {
        enabled true
    }
}
```

This will add `pmd` to your project. If you want to enable uploading of reports when running `check` task you can do that by setting `uploadReports`to `true` under PMD configuration.

```groovy
soter {
    pmd {
        enabled true|*false*
        uploadReports true|*false*
    }
}
```