This is a tentative roadmap/TODO list for Brakeman.

## 1.9

* Optional intra-procedural data flow for simple helper methods
* Switch to `json` gem, or make `multi_json` work
* Output Brakeman version
* Output scan duration
* Reduce Sexp creation
* Fix "Unhandled resource option"
* Session check is looking for `Rails3::...` which is silly
* _Fix [YAML.load false positive](https://github.com/presidentbeef/brakeman/issues/142)_
* Fix [false positive on redirect to association](https://github.com/presidentbeef/brakeman/issues/111)

## 2.0

* Handle Rails 4 [strong parameters](https://github.com/presidentbeef/brakeman/issues/88)
* Update to RubyParser 3.0
* Add libs to call index
* False positive configuration
* Fix how mixin methods are handled - need to be duped
* Standardize default config file location
* Move `test/tests/test_*` to `test/tests/*`
* Move Checks information into Tracker#report where it makes sense
* Prettier HTML output

## Some Day

* Add remediation steps to warnings when created
* Add `number_with_delimiter`, etc, to known bad, but have to check for `:raise => true`
* Better highlighting of user input in HTML output