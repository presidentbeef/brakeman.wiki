```
======================================================
Used jruby 1.6.5 (ruby-1.8.7-p330) (2011-10-25 9dcd388) (OpenJDK 64-Bit Server VM 1.6.0_22) [linux-amd64-java]
Started at Fri Dec 23 14:23:54 -0800 2011
Finished at Fri Dec 23 14:32:09 -0800 2011
Scanned 2 path(s)
Total time: 495.371000051498s
-------------------------------------------------------
../nventory/trunk/server/ @ Fri Dec 23 14:24:30 -0800 2011
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                  458.897000 (458.897000)
  controller_alias_processing: 416.212000 (416.213000)
  all_checks:                    16.746000 (16.746000)
  check_execute:                 16.741000 (16.741000)
  check_render:                  15.319000 (15.319000)
  parse_ruby:                    11.686003 (11.694004)
  template_processing:             7.492005 (7.469004)
  check_cross_site_scripting:      3.259000 (3.259000)
  template_alias_processing:       3.045000 (3.045000)
  check_mass_assignment:           1.790000 (1.790000)
-------------------------------------------------------
../redmine/ @ Fri Dec 23 14:23:54 -0800 2011
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    36.469000 (36.468000)
  parse_ruby:                    15.194999 (15.207999)
  controller_alias_processing:     5.774000 (5.774000)
  all_checks:                      4.975000 (4.975000)
  check_execute:                   4.963000 (4.963000)
  check_render:                    4.843000 (4.843000)
  library_processing:              2.246001 (2.244001)
  template_processing:             2.199002 (2.202002)
  template_alias_processing:       1.736001 (1.741001)
  check_cross_site_scripting:      1.269000 (1.269000)
======================================================
```

```

======================================================
Used ruby 1.9.3p0 (2011-10-30 revision 33570) [x86_64-linux]
Started at 2011-12-23 14:32:11 -0800
Finished at 2011-12-23 14:55:26 -0800
Scanned 2 path(s)
Total time: 1392.24s
-------------------------------------------------------
../nventory/trunk/server/ @ 2011-12-23 14:33:12 -0800
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                1331.710000 (1333.798448)
  controller_alias_processing: 1246.600000 (1246.828695)
  all_checks:                    49.370000 (49.457471)
  check_execute:                 47.490000 (47.545682)
  check_render:                  47.470000 (47.507890)
  check_cross_site_scripting:    15.970000 (16.007400)
  template_processing:           15.900000 (15.849168)
  check_mass_assignment:           9.230000 (9.251834)
  parse_ruby:                      8.820000 (8.953280)
  check_sql:                       6.520000 (6.516719)
-------------------------------------------------------
../redmine/ @ 2011-12-23 14:32:11 -0800
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    60.530000 (61.229419)
  all_checks:                    17.380000 (17.429519)
  check_execute:                 15.520000 (15.561938)
  controller_alias_processing:   14.200000 (14.217673)
  check_render:                  13.700000 (13.713032)
  parse_ruby:                    11.330000 (11.384419)
  check_cross_site_scripting:      4.600000 (4.603644)
  template_alias_processing:       3.650000 (3.643523)
  template_processing:             3.620000 (3.657951)
  library_processing:              2.080000 (2.091750)
======================================================
```

`rvm all do ./conductor.rb ../redmine/ ../nventory/trunk/server/ >> output`

Intel(R) Xeon(R) CPU E5430 @ 2.66GHz x 8