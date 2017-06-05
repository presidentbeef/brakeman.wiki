This is a tentative roadmap/TODO list for Brakeman. Note that these are deadline versions, not necessarily the version the feature/fix will appear in. Items in _italics_ have been merged into master.

## 1.9

* _Update to RubyParser 3.0_
* _Handle Rails 4 [strong parameters](https://github.com/presidentbeef/brakeman/issues/88)_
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

## 2.0

* _Standardize default config file location_
* _Relative paths by default for JSON_
* _Remove `timestamp` from JSON output_
* _Combine YAML/Marshal/CSV `load` checks into single check_
* _Change "Cross-Site Request Forgery" to "Cross Site Request Forgery"_
* _Normalize SQL CVE warning messages to be less verbose_
* _Normalize warning messages in general_
* _Move `test/tests/test_*` to `test/tests/*`_
* _Bump confidence on mass assignment with `attr_protected` to medium_
* _Fix false positive reports of `Model#id` and `to_json`_

## 2.1

* _Allow `--compare` and `-o`/`-f` together for nicer diff reports_
* _Split into two packages, brakeman + brakeman-min_
* _Add `Tracker#warnings` instead of `Tracker#checks.all_warnings`_
* _Fix how mixin methods are handled - need to be duped_

## 2.4

* _Scan all versions in Gemfile.lock instead of special cases_

## 2.4.1

* CVEs only

## 2.4.2

* Bugfixes/Internal improvements only

## 2.5.0

* _Reorganize CVE checks_
* _Support `before_action` for Rails 4_
* Support latest RailsLTS

## 2.x

* _False positive configuration_
* Get rid of `Tracker#check_initializers` and `FindCall`
* Scan helpers and make them available in views for inter-procedural analysis

## 3.0
* _Add libs to call index_
* _Add ability to have optional checks not enabled by default_
* _Make `--separate-models` the default_
* In `BaseCheck`, only set `@has_user_input` once (i.e. `||=`) to match first not last (maybe)
* _Make `CheckSymbolDoS` an optional check_
* Find a way to update ruby_parser and offset wrong line numbers
* _Do not format local variables as "local var"_
* _Add warnings for rendering `text`, `inline`_
* _File disclosure CVEs check_

## 3.1

* Refactor XSS checks to have easier shared code

## 4.0

* Switch to `-f plain` for default report
* Something like `--report-direct` by default?
* [`-z` by default](https://github.com/presidentbeef/brakeman/issues/852)

## Some Day

* Add remediation steps to warnings when created
* Add `number_with_delimiter`, etc, to known bad, but have to check for `:raise => true`
* Better highlighting of user input in HTML output
* _Add `rel="noreferrer"` to HTML report links_
* Prettier HTML output
* Rescue divide by zero errors (and turn into warnings...?)