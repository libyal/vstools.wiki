The libyal projects use the Visual Studio tools for:

* generating Visual Studio solution and project files from the autotools configurations
* converting Visual Studio solution and project files to different versions of Visual Studio for testing on AppVeyor

**NOTE: this project has been written with primary libyal in mind and likely does not work well for other projects.**

How to use:

* [scripts/msvscpp-convert.py](https://github.com/libyal/vstools/wiki/msvscpp-convert-script)

### Project status

[Github Actions](https://github.com/libyal/vstools/actions) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/)
--- | --- | ---
![test_docker](https://github.com/libyal/vstools/workflows/test_docker/badge.svg) | [![Build status](https://ci.appveyor.com/api/projects/status/pp3oqqaqh8eflalt?svg=true)](https://ci.appveyor.com/project/joachimmetz/vstools) | [![Coverage Status](https://coveralls.io/repos/github/libyal/vstools/badge.svg?branch=master)](https://coveralls.io/github/libyal/vstools?branch=master)