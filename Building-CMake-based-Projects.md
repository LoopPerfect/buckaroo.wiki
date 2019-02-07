(Buck)aroo takes Reproducibility & Cross Compilation very seriously.
CMake does not guarantee this and does not enforce hermetic builds.

A pure Buck build is preferable but if you have an existing CMake build, wrapping it will get you of the ground quickly.
We have created https://github.com/LoopPerfect/utils.bzl to make this process convenient.

Note: Many libraries are simple enough to be ported via simple glob patterns like described in [cxx_library](https://buckbuild.com/rule/cxx_library.html).

## Wrapping CMake build

This defers the whole build to CMake. 
This is the most pragmatic way to port a CMake project.

```python
load('//:utils.bzl', 'cmake', 'extract' , 'extractFolder')

cmake(
  name = 'cmake',
  prefix = 'dist',
  targets = ['install'],
  srcs = glob([
    'include/**',
    'srcs/**',
    '*.txt'
  ])
)

prebuilt_cxx_library(
  name = 'foo',
  header_namespace = '',
  shared_lib = extract(':cmake', 'dist/lib/libfoo.so'),
  static_lib = extract(':cmake', 'dist/lib/libfoo.a'),
  header_dirs = [ 
    extractFolder(':xerces-cmake', 'dist/include')
  ]
)
 
```

This build will seamlessly integrate your cmake build into the buck build. 

Buck will cache your build artefacts.
A caveat of this approach is that Buck will not be able to optimize your build and you won't be able to benefit from buck's parallelization and scheduling strategies.

Next section demonstrates how you can mitigate the caveats by only using CMake for configuration: 

## Wrapping CMake Configure Step Only

This is a minimal wrapper over cmakes configure step.
Many CMake projects have a simple structure and generate a few configuration based files (usually '.in').
If this is the case for your project, this template could be for you. 

This snipped shows you how to wrap cmake, extract a generated `config.h` and use it in buck.

```python
load('//:utils.bzl', 'cmake')

cmake(
  name = 'config',
  srcs = glob([ # declare all files needed for cmake   
    'src/**', 
    'CMakeLists.txt'
  ]),
)

cxx_library(
  name = 'foo',
  header_namespace = '',
  exported_headers = subdir_glob([
    'include', '**/*.h'
  ]),
  headers = {'foo/config.h': extract(':cmake', 'include/config.h')},
  srcs = glob(['src/**/*.c', 'src/**/*.cpp'])
  visibility = ['PUBLIC']
)
 
```

This approach still has a dependency on cmake but you will have all the benefits of a buck build.

Buck will be able to cache, parallelize and optimize your build.
Buck will be able to perform LTO (if desired) and choose to make a shared or static builds based on your needs.

You may consider to generate the `config.h` for each target platform and check the `config.h` into your VCS or rewrite the generation in python.
