cmake internally uses find_package() to locate packages in order to satisfy dependencies.
It sometimes happens that find_package is unable to locate the package.
find_package() works by looking at a .pc extension file that describes a package
The .pc files have a string called 'prefix' which is used to locate the exact package

In case a package is not found, but the .pc file exists:
Open the <package>.pc file and note down the prefix

Append the prefix to CMAKE_PREFIX_PATH environment variable and rerun cmake