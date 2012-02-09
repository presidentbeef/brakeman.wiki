**Brakeman 1.3.0**

```
======================================================
Used jruby 1.7.0.dev (ruby-1.9.3-p28) (2012-01-27 3163d6c) (OpenJDK 64-Bit Server VM 1.6.0_22) [linux-amd64-java]
Started at 2012-02-08 14:08:11 -0800
Finished at 2012-02-08 14:09:43 -0800
Scanned 2 path(s)
Total time: 92.09000015258789s
-------------------------------------------------------
../nventory/trunk/server/ @ 2012-02-08 14:08:44 -0800
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                    59.136000 (59.136000)
  parse_ruby:                    12.046000 (12.049000)
  template_processing:             8.690997 (8.685997)
  index_call_sites:                6.315000 (6.315000)
  all_checks:                      3.426000 (3.426000)
  check_cross_site_scripting:      3.423000 (3.423000)
  template_alias_processing:       3.417000 (3.423000)
  check_mass_assignment:           2.799000 (2.799000)
  check_link_to:                   1.852000 (1.852000)
  check_execute:                   0.915000 (0.915000)
-------------------------------------------------------
../redmine/ @ 2012-02-08 14:08:11 -0800
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    32.950000 (32.950000)
  parse_ruby:                    15.951000 (15.952000)
  library_processing:              2.632001 (2.634001)
  index_call_sites:                2.371000 (2.371000)
  template_processing:             2.291998 (2.293998)
  template_alias_processing:       1.885000 (1.885000)
  all_checks:                      1.172000 (1.172000)
  check_cross_site_scripting:      1.139000 (1.138000)
  model_alias_processing:          0.628000 (0.629000)
  controller_processing:           0.366000 (0.367001)
======================================================
======================================================
Used ruby 1.9.3p0 (2011-10-30 revision 33570) [x86_64-linux]
Started at 2012-02-08 14:04:32 -0800
Finished at 2012-02-08 14:08:04 -0800
Scanned 2 path(s)
Total time: 210.94000000000003s
-------------------------------------------------------
../nventory/trunk/server/ @ 2012-02-08 14:05:17 -0800
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                  167.140000 (167.387690)
  index_call_sites:              38.880000 (38.733748)
  template_processing:           19.930000 (19.784595)
  all_checks:                    15.380000 (15.377155)
  check_cross_site_scripting:    14.750000 (14.747721)
  check_mass_assignment:         10.860000 (10.863443)
  parse_ruby:                      8.870000 (8.851872)
  check_link_to:                   8.680000 (8.690533)
  template_alias_processing:       4.980000 (4.938768)
  controller_processing:           1.190000 (1.155302)
-------------------------------------------------------
../redmine/ @ 2012-02-08 14:04:32 -0800
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    43.800000 (44.061336)
  parse_ruby:                    12.140000 (11.900348)
  index_call_sites:                7.460000 (7.421273)
  template_processing:             3.960000 (4.024934)
  template_alias_processing:       3.820000 (3.796112)
  all_checks:                      2.410000 (2.413412)
  library_processing:              2.330000 (2.292075)
  check_cross_site_scripting:      2.120000 (2.112267)
  model_alias_processing:          1.210000 (1.189349)
  controller_processing:           0.790000 (0.768184)
======================================================
```

**Brakeman 1.2.2**
```
======================================================
Used jruby 1.7.0.dev (ruby-1.9.3-p28) (2012-01-27 3163d6c) (Java HotSpot(TM) 64-Bit Server VM 1.7.0_02) [linux-amd64-java]
Started at 2012-01-27 11:42:35 -0800
Finished at 2012-01-27 11:52:00 -0800
Scanned 2 path(s)
Total time: 564.5819997787476s
-------------------------------------------------------
../nventory/trunk/server/ @ 2012-01-27 11:44:02 -0800
  66 controllers, 59 models, 1568 templates, 0 errors
  total_time:                  478.064000 (478.064000)
  parse_ruby:                    15.796999 (15.809999)
  template_processing:             7.989002 (7.967002)
  index_call_sites:                5.991000 (5.991000)
  all_checks:                      3.525000 (3.525000)
  check_cross_site_scripting:      3.518000 (3.518000)
  template_alias_processing:       3.487000 (3.491000)
  check_mass_assignment:           1.911000 (1.911000)
  controller_processing:           1.042001 (1.044000)
  model_alias_processing:          0.433001 (0.433001)
-------------------------------------------------------
../redmine/ @ 2012-01-27 11:42:35 -0800
  52 controllers, 70 models, 531 templates, 0 errors
  total_time:                    86.504000 (86.504000)
  parse_ruby:                    29.890000 (29.897000)
  library_processing:              4.188000 (4.190000)
  template_processing:             3.481000 (3.473999)
  template_alias_processing:       3.298000 (3.301000)
  index_call_sites:                2.472000 (2.472000)
  all_checks:                      1.645000 (1.645000)
  check_cross_site_scripting:      1.642000 (1.642000)
  model_alias_processing:          1.216000 (1.216000)
  model_processing:                0.951999 (0.954999)
======================================================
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
======================================================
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

To run benchmarks:

```
git clone git://github.com/presidentbeef/brakeman.git
cd brakeman
git checkout benchmark
git merge master
ruby ./conductor.rb /path/to/a_rails_app/
```

I ran:
`rvm all do ./conductor.rb ../redmine/ ../nventory/trunk/server/ >> output`

Intel(R) Xeon(R) CPU E5430 @ 2.66GHz x 8