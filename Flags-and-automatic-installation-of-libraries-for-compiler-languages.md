Example of .yaml file:

```yaml
includes: 
  - hdf5.h
flag_sets:
  - inc_paths: [ ext/boost/install/include ]
  - lib_paths: [ ext/boost/install/lib ]
load_sets:
  - systems: [ "Ubuntu Linux >= 16.04 <= 22.10", "Debian >= 6" ]
    command: "gksudo apt-get install libhdf5-dev"
  - systems: [ Arch ]
    command: "gksudo pacman -S hdf5"
```

`systems` works with os.platform() name (which can be notably 'aix', 'darwin', 'freebsd', 'linux', 'openbsd', 'sunos', 'win32') or with distribution name (found with the great [getos](https://github.com/retrohacker/getos) tools). Additionally, it is possible to specify bounds or equality with release number. For instance "Ubuntu Linux == 16.04", "Ubuntu Linux >= 16.04 <= 22.10", ...

`flag_sets` are designed as nsmake commands. Current flag types are
* inc_paths
* lib_paths
* lib_names
* cpp_flags

(gpu_flags, foo_flags, bar_flags are of course planned...)

