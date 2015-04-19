Brakeman is a static analysis tool for finding security vulnerabilities in Rails applications. Point it at the root directory of your Rails application code and it will generate a report listing any potential vulnerabilities it has found.

### Advantages

Unlike typical website vulnerability scanners, such as [SkipFish](http://code.google.com/p/skipfish/), [WebInspect](https://h10078.www1.hp.com/cda/hpms/display/main/hpms_content.jsp?zn=bto&cp=1-11-201-200^9570_4000_100__), [Burp Suite](http://portswigger.net/suite/), etc., brakeman scans your source code for vulnerabilities. This means security testing can begin at any stage of development. There is no need for deployment or setting up the full web stack. In fact, your code does not even need to be fully functional.

Because brakeman does not rely on following links on your website, it can perform a more thorough scan of your application. It is also possible to find vulnerabilities before they are actually exploitable from the live website.

Brakeman can also check your Rails application for specific global settings or best practices.

Each check is performed independently, so it is possible to run only a specific check or a subset of all available checks. Adding checks is also fairly simple, depending on what information the check requires.

### Tools

- [overcommit](https://github.com/brigade/overcommit) is a fully configurable and extendable Git hook manager with out-of-the-box support for running Brakeman as a Git pre-commit hook.

### Brakeman Users

Are you using Brakeman? Want to know who is? Check out [this page](https://github.com/presidentbeef/brakeman/wiki/Brakeman-Users) to view or add your company to the list of those who have adopted Brakeman.

We also have a [list of "Brakeman as a Service" providers](https://github.com/presidentbeef/brakeman/wiki/Brakeman-as-a-Service).

### Reporting Problems

Please [report](https://github.com/presidentbeef/brakeman/issues) any problems you have when using Brakeman!

For more information about reporting an issue with Brakeman or submitting a pull request, please read [this page](https://github.com/presidentbeef/brakeman/wiki/How-to-Report-a-Brakeman-Issue).

### Future Brakeman

See the [Roadmap](https://github.com/presidentbeef/brakeman/wiki/Roadmap) for planned features/fixes.

### More Information

The [main Brakeman site](http://brakemanscanner.org) has much more information about using Brakeman.

Check out these [videos](http://brakemanscanner.org/docs/video/) for a nice introduction.