**Brakeman 1.2.2**
```
======================================================
Used jruby 1.6.5 (ruby-1.8.7-p330) (2011-10-25 9dcd388) (OpenJDK 64-Bit Server VM 1.6.0_22) [linux-amd64-java]
Started at Thu Jan 26 13:17:21 -0800 2012
Finished at Thu Jan 26 13:25:56 -0800 2012
Scanned 2 path(s)
Total time: 515.036000013351s
-------------------------------------------------------
../nventory/trunk/server/ @ Thu Jan 26 13:17:55 -0800 2012
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                  480.528000 (480.528000)
  parse_ruby:                    11.912002 (11.921003)
  template_processing:             7.799994 (7.777995)
  index_call_sites:                6.678000 (6.678000)
  all_checks:                      3.271000 (3.271000)
  check_cross_site_scripting:      3.267000 (3.267000)
  template_alias_processing:       3.192999 (3.192999)
  check_mass_assignment:           1.820000 (1.820000)
  controller_processing:           0.642998 (0.641999)
  model_alias_processing:          0.366000 (0.365000)
-------------------------------------------------------
../redmine/ @ Thu Jan 26 13:17:21 -0800 2012
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    34.502000 (34.502000)
  parse_ruby:                    15.929000 (15.937000)
  index_call_sites:                2.473000 (2.473000)
  library_processing:              2.406000 (2.408001)
  template_processing:             2.243004 (2.231004)
  template_alias_processing:       1.874000 (1.880000)
  all_checks:                      1.233000 (1.233000)
  check_cross_site_scripting:      1.209000 (1.209000)
  model_alias_processing:          0.608001 (0.609000)
  model_processing:                0.419000 (0.418000)
=======================================================
======================================================
Used ruby 1.9.3p0 (2011-10-30 revision 33570) [x86_64-linux]
Started at 2012-01-26 13:25:58 -0800
Finished at 2012-01-26 13:51:54 -0800
Scanned 2 path(s)
Total time: 1563.91s
-------------------------------------------------------
../nventory/trunk/server/ @ 2012-01-26 13:26:50 -0800
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                1512.410000 (1504.476025)
  index_call_sites:              18.860000 (18.754396)
  template_processing:           16.910000 (16.968215)
  parse_ruby:                      9.820000 (9.821606)
  all_checks:                      6.660000 (6.657333)
  check_cross_site_scripting:      5.620000 (5.595912)
  template_alias_processing:       5.350000 (5.321491)
  check_mass_assignment:           2.560000 (2.549320)
  controller_processing:           1.390000 (1.357792)
  model_alias_processing:          0.680000 (0.645864)
-------------------------------------------------------
../redmine/ @ 2012-01-26 13:25:58 -0800
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    51.500000 (51.619307)
  parse_ruby:                    12.920000 (13.005168)
  index_call_sites:                8.040000 (7.984900)
  template_processing:             4.280000 (4.398954)
  template_alias_processing:       3.940000 (3.915498)
  all_checks:                      2.830000 (2.842865)
  check_cross_site_scripting:      2.220000 (2.230458)
  library_processing:              2.050000 (2.014953)
  model_alias_processing:          1.290000 (1.412713)
  model_processing:                0.970000 (0.940665)
=======================================================
```

`rvm all do ./conductor.rb ../redmine/ ../nventory/trunk/server/ >> output`

Intel(R) Xeon(R) CPU E5430 @ 2.66GHz x 8