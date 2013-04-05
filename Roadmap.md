This is a tentative roadmap/TODO list for Brakeman. Note that these are deadline versions, not necessarily the version the feature/fix will appear in. Items in _italics_ have been merged into master.

## 1.9

* _Optional intra-procedural data flow for simple helper methods_
* _Switch to `multi_json` gem_
* _Output Brakeman version_
* _Output scan duration_
* _Reduce Sexp creation_
* _Fix "Unhandled resource option")_
* _Session check is looking for `Rails3::...` which is silly_
* _Fix [YAML.load false positive](https://github.com/presidentbeef/brakeman/issues/142)_
* _Fix [false positive on redirect to association](https://github.com/presidentbeef/brakeman/issues/111)_

## 1.9.3

* _Handle `append_before_filter` and `prepend_before_filter`_
* _Add "render path" to JSON output_
* _Warning identifiers_
* _[Expand `skip_before_filter` check](https://github.com/presidentbeef/brakeman/issues/199)_
* _[Support for Slim](https://github.com/presidentbeef/brakeman/issues/214)_

## 1.9.4
Bug fixes/CVEs only!

## 1.9.5
Bug fixes/CVEs only!

* [Arel false positive in SQL](https://github.com/presidentbeef/brakeman/issues/245)

## 2.0

* _Handle Rails 4 [strong parameters](https://github.com/presidentbeef/brakeman/issues/88)_
* _Update to RubyParser 3.0_
* Fix how mixin methods are handled - need to be duped
* Standardize default config file location
* Move `test/tests/test_*` to `test/tests/*`
* Remove `timestamp` from JSON output
* Relative paths by default for JSON
* Combine YAML/Marshal/JSON/CSV `load` checks into single check
* Change "Cross-Site Request Forgery" to "Cross Site Request Forgery"
* Normalize SQL CVE warning messages to be less verbose
* Bump confidence on mass assignment with `attr_protected` to medium
* Fix false positive reports of `Model#id` and `to_json`

## 2.1

* Get rid of `Tracker#check_initializers` and `FindCall`
* Allow `--compare` and `-o`/`-f` together for nicer diff reports
* Split into two packages, brakeman + brakeman-min

## 2.x

* False positive configuration
* Scan helpers and make them available in views for inter-procedural analysis
* Add libs to call index

## Some Day

* Add remediation steps to warnings when created
* Add `number_with_delimiter`, etc, to known bad, but have to check for `:raise => true`
* Better highlighting of user input in HTML output
* Add `rel="noreferrer"` to HTML report links
* Clean up RubyParser "warnings"
* Prettier HTML output
* Move Checks information into Tracker#report where it makes sense