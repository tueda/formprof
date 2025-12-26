# formprof

[![PyPI version](https://badge.fury.io/py/formtools-formprof.svg)](https://pypi.org/project/formtools-formprof/)

A profiler for analyzing [FORM](https://github.com/form-dev/form) logs.

## Installation

```sh
pip install formtools-formprof
```

## Usage

```sh
formprof example.log
```

Below is the first part of the profiling output for `example.frm` from the [Forcer](https://github.com/benruijl/forcer) library.
```
module                    expr            time          start   end  genterms  outterms   bytes
load-topologies-2         FORCERnotation  0.12  38.71%   0.03  0.15       691       691  451092
momrewrite-Md107-3        DRMd107         0.02   6.45%   0.21  0.23         1         1     148
starting with 6 edges     F               0.02   6.45%   0.25  0.27         4         4     472
Forcer-start              F               0.02   6.45%   0.00  0.02         2         2     520
DotRewrite-Md45           DRMd45          0.02   6.45%   0.19  0.21         1         1      84
load-topologies-3         F               0.01   3.23%   0.15  0.16         2         2     552
recognition-2a            F               0.01   3.23%   0.16  0.17         2         2    1036
dotrewrite-d45-2-prepare  DRMd45          0.01   3.23%   0.18  0.19         1         1     104
DotRewrite-4              F               0.01   3.23%   0.24  0.25         4         4     336
end insertion             Fd107           0.01   3.23%   0.27  0.28         5         5     420
```

Below is the first part of the profiling output for the same log file with the `-t` option.
```
module                         expr            count  time           start   end  genterms  outterms   bytes
*                                                109  0.31  100.00%
+- load-topologies*                                3  0.14   45.16%
| +- load-topologies-2         FORCERnotation         0.12   38.71%   0.03  0.15       691       691  451092
| +- load-topologies-3         F                      0.01    3.23%   0.15  0.16         2         2     552
| +- load-topologies-1         FORCERnotation         0.01    3.23%   0.02  0.03       691       691  415312
+- DotRewrite*                                     7  0.03    9.68%
| +- DotRewrite-Md45           DRMd45                 0.02    6.45%   0.19  0.21         1         1      84
| +- DotRewrite-4              F                      0.01    3.23%   0.24  0.25         4         4     336
| +- DotRewrite-1              F                      0.00    0.00%   0.17  0.17         2         2     292
| +- DotRewrite-2*                                 3  0.00    0.00%
| | +- DotRewrite-2            F                      0.00    0.00%   0.17  0.17         2         2     256
| | +- DotRewrite-2            DRMd45                 0.00    0.00%   0.17  0.17         1         1     112
| | +- DotRewrite-2            DRMd107                0.00    0.00%   0.17  0.17         1         1     148
| +- DotRewrite-Md107          DRMd107                0.00    0.00%   0.24  0.24         3         3     256
+- momrewrite*                                     6  0.03    9.68%
| +- momrewrite-Md107*                             3  0.02    6.45%
| | +- momrewrite-Md107-3      DRMd107                0.02    6.45%   0.21  0.23         1         1     148
| | +- momrewrite-Md107-2      DRMd107                0.00    0.00%   0.23  0.23         2         2     276
| | +- momrewrite-Md107-1      DRMd107                0.00    0.00%   0.23  0.23         2         2     276
| +- momrewrite-Md45*                              3  0.01    3.23%
|   +- momrewrite-Md45-3       DRMd45                 0.01    3.23%   0.17  0.18         1         1     112
|   +- momrewrite-Md45-2       DRMd45                 0.00    0.00%   0.18  0.18         1         1     112
|   +- momrewrite-Md45-1       DRMd45                 0.00    0.00%   0.18  0.18         1         1     112
+- starting with 6 edges       F                      0.02    6.45%   0.25  0.27         4         4     472
```


## License

[MIT](https://github.com/tueda/formprof/blob/main/LICENSE)
