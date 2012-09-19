_(Work in progress)_

Reporting issues is one of the most helpful ways of improving Brakeman. 

## Submitting an Issue

Before submitting an issue, please run Brakeman in debug mode (`brakeman -d`). This will provide much more information and full stack traces for any exceptions.

Issues should be submitted to the Brakeman [Github repo](https://github.com/presidentbeef/brakeman/issues).

See below for how to report different types of problems.

### Crashes

The worst bugs are when an error causes Brakeman to exit prematurely and not generate a report. Please report these!

When reporting a crash, please include the stack trace.

### "Hangings" or "Stucks" Scans

If Brakeman appears to hang (output is not updating), please read [these instructions](http://brakemanscanner.org/docs/troubleshooting/hanging/).

### Parse Errors

If Brakeman reports a parse error, please read [these instructions](http://brakemanscanner.org/docs/troubleshooting/parse_errors/).

### Other Errors

The best way to view errors is in the HTML report. If errors are encountered during the scan, click "Exceptions raised during the analysis (click to see them)" to view the errors.

When reporting an error, please include all information about the error, including the full stack trace (run Brakeman with the `-d` option and then click the "Location" column to view the full stack trace).

### False Positives/False Negatives



## Submitting a Pull Request

### Preparing a Test