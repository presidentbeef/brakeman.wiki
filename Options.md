### Output Options

**Output File**

To specify an output file for the results:

    brakeman -o output_file path/to/rails/app/root

**Output Format**

The output format is determined by the file extension used with the `-o` option or by using the `-f` option. Current options are: `text`, `html`, `tabs`, and `csv`.

**Message Length**

By default, brakeman truncates warning messages to 100 characters. The `--message-limit` option can be used to adjust this. Setting the limit to `-1` will disable truncation completely.

**Quiet Operation**

To suppress informational warnings and just output the report:

    brakeman -q path/to/rails/app/root

**Debugging Information**

To see all kinds of debugging information:

    brakeman -d path/to/rails/app/root

### Scanning Options

**Specify Path to Application**

Usually the path to the Rails app is the last argument. Optionally, the `--path` option can be used to specify a path.

**Manually Turn on XSS Protection**

If you are using the `rails_xss` gem, but Brakeman is not detecting it, the `--escape-html` option will use Erubis for rendering ERB files and turn on HTML escaping.

**Manually Turn on Rails 3 Support**

Brakeman should detect Rails 3 applications, but if not the `-3` will switch Brakeman to Rails 3 mode.

**Specifying Which Checks to Run**

Specific checks can be skipped, if desired. The name needs to be the correct case. For example, to skip looking for default routes (`DefaultRoutes`):

    brakeman -x DefaultRoutes path/to/rails/app/root

Multiple checks should be separated by a comma:

    brakeman -x DefaultRoutes,Redirect path/to/rails/app/root

To do the opposite and only run a certain set of tests:

    brakeman -t SQL,ValidationRegex path/to/rails/app/root

**Report Routes**

To see what actions brakeman has detected as being routes, use the `--routes` option.

### Warning Options

**Ignore Safe Methods**

To indicate certain methods are "safe":

    brakeman -s benign_method,totally_safe path/to/rails/app/root

**Assume Unknown Methods are Safe**

By default, brakeman will assume that unknown methods involving untrusted data are dangerous. For example, this would raise a warning:
```erb
    <%= some_method(:option => params[:input]) %>
```

To only raise warnings only when untrusted data is being directly used:

    brakeman -r path/to/rails/app/root

**Ignore Model Output**

By default, brakeman will report unescaped model attributes as dangerous. To disregard these warnings, use `--ignore-model-output`

**Set Minimum Confidence Level**

To only report warnings at or above a certain confidence level, use the `-w` option.

1. Weak confidence
2. Medium confidence
3. High confidence

For example, to only show high confidence warnings:

    brakeman -w3 /path/to/rails/app/root

See [[Confidence Levels]] for more information.

### Configuration

See [[Configuration Files]] for information on storing configuration options.