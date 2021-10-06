OpenBLAS causes failure in deterministic tests.
* 0.3.10 is known good
* 0.3.12 yum-installed failed sulfur (Intel Skylake). Builds from source work as expected.
* 0.3.14 spack built is broken. epyc-server(AMD zen2)
* 0.3.17 and 0.3.18 are known good.
It is likely that 0.3.12-0.3.14 are bad on x86.