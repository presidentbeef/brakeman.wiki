Here are some miscellaneous tips for using brakeman.

**Quick and Easy**

The simplest way to run brakeman is to run it from the base directory of your Rails application:

    [justin@localhost test-app]$ ls
    app/  config/  db/  doc/  lib/  log/  public/  Rakefile  README  script/  temp  test/  tmp/  vendor/
    [justin@localhost test-app]$ brakeman

This will output a report directly to the console, which is good for getting a quick look at the state of your code.
