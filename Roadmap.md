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

## 1.9.2

* Handle `append_before_filter` and `prepend_before_filter`
* Add "render path" to JSON output
* Warning identifiers

## 2.0

* _Handle Rails 4 [strong parameters](https://github.com/presidentbeef/brakeman/issues/88)_
* _Update to RubyParser 3.0_
* Add libs to call index
* Scan helpers and make them available in views for interprocedural analysis
* False positive configuration
* Fix how mixin methods are handled - need to be duped
* Standardize default config file location
* Move `test/tests/test_*` to `test/tests/*`
* Move Checks information into Tracker#report where it makes sense
* Remote `timestamp` from JSON output
* Prettier HTML output (?)
* Relative paths by default for JSON
* Split into two packages, brakeman + brakeman-min

## 2.1
* Get rid of `Tracker#check_initializers` and `FindCall`
* Allow `--compare` and `-o`/`-f` together for nicer diff reports

## Some Day

* Add remediation steps to warnings when created
* Add `number_with_delimiter`, etc, to known bad, but have to check for `:raise => true`
* Better highlighting of user input in HTML output
* Clean up RubyParser "warnings"