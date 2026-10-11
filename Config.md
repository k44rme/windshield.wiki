Config contains some settings such as: information about include path, is include path needed to be added or not and etc.

## Settings

For now, windshield config doesn't have much options.

### include_path option

Type: string/const char *.

Adds specified path before header name, if add_include_path option is true. For example, in our config we have "include_path = 'include/'" and "add_include_path = true". So, in that case, windshield will try to find our header in "include/" directory.

> [!warning]
> '/' at the end of the folder is required

### add_include_path option

Type: boolean

Windshield will try to find specified header in the root, if false. And if true, windshield will try to find specified header in the specified include path.

