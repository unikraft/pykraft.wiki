# UNICORE tools

Welcome to the UNICORE tools wiki!

The UNICORE tools are a set of tools to automatically build images of operating systems targeting applications. The toolchain will include the following tools:
1. **Decomposition tool** to assist developers in breaking existing monolithic software into smaller components.
2. **Dependency analysis tool** to analyse existing, unmodified applications to determine which set of libraries and OS primitives are absolutely necessary for correct execution.
3. **Automatic build tool** to match the requirements derived by the dependency analysis tools to the available libraries constructed by the OS decomposition tools.
4. **Verification tool** to ensure that the functionality of the resulting, specialized OS+application matches that of the application running on a standard OS. The tool will also take care of ensuring software quality.
5. **Performance optimization tool** to analyse the running specialized OS+application and to use this information as input to the automatic build tools so that they can generate even more optimized images.

For now only the **Dependency analysis tool** and the **Automatic build tool** are available.

## 1. Installation

The toolchain is written in golang/go. Please install [go](https://golang.org) and read the [golang wiki](https://github.com/golang/go/wiki) to set up your environment.

Once go is installed, please run the `Makefile` to get dependencies and build the toolchain. You can also download yourself the dependencies by running the following commands:

```
go get -v github.com/fatih/color
go get -v github.com/akamensky/argparse
go get -v github.com/awalterschulze/gographviz
go get -v github.com/unikraft/tools/dependtool
go get -v github.com/unikraft/tools/buildtool
```

## 2. Getting started 

As stated previously, the toolchain contains 5 different tools. You can either completely run the toolchain or specify which tool to use. The default behaviour executes all the tools. To execute a specific tool, use one of the following arguments:

* `--dep`: runs only the dependency analysis tool.
* `--build`: runs only the automatic build tool.
* `--verif`: runs only the dependency analysis tool (**Not implemented**).
* `--perf`: runs only the dependency analysis tool (**Not implemented**).

### 3.1 Dependency analysis Tool

The objective of the dependency analysis tool is to gather, for the target applications, which software in the operating system they actually use. Such software will include shared libraries, other applications, core kernel components, kernel modules, and so forth.

The dependency analysis tool relied on two sub-modules: static and dynamic analysers and requires a binary application as input. For the dynamic analysis, different tests should be used to explore execution paths of a particular application. In order to do it, the dependency tool provides two different procedures: either passing a test file as argument which contains internal commands to test the current application (e.g., SQL queries for a database, ...) or either to perform manually tests by specifying a duration to test.

The dependency analysis tool uses the following arguments:

* `-p` or `--program`: the name (or path) of the application to analyse. This argument is **required**.
* `-d` or `--display`: save results as txt file(s) and graph(s) as PNG file(s). By default, this argument is set to **false**
* `-v` or `--verbose`: computes dependencies of dependency. By default, this argument is set to **false**

* `-o` or `--options`: extra options/parameters needed by a given application (e.g, configuration file, pid file, ...). [_dynamic analysis_]
* `-w` or `--waitTime`: the time (in secondes) for external tests. By default, this argument is set to **60** 
secondes. [_dynamic analysis_]
* `-t` or `--testFile`: the path to the test file (.txt). [dynamic analysis]
* `-b` or `--background`: specify if a given process is a daemon process (e.g., database, ...). By default, this argument is set to **true**. [_dynamic analysis_]

**Note:** Several test files can be found in the _tests_ folder within the dependency analysis folder. 

### 3.2 Automatic Build Tool

Given a list of dependencies obtained with the dependency analysis tool, the tool will automatically build an OS image (kernel and filesystem) that can run, out of the box, the target application(s). The tool is also divided into two components: a controller written in golang and the [Unikraft build system](https://github.com/unikraft/unikraft).

Please read the Unikraft's documentation to get further information: [http://www.unikraft.org](http://www.unikraft.org)

**Important:** You must download [Unikraft](https://github.com/unikraft/unikraft) and have the following structure to use the automatic build tool: 

```
my-workspace/
├── apps/
├── libs/
└── unikraft/
``` 

The automatic build tool uses the following arguments:

* `-p` or `--program`: the name (or path) of the application to analyse. This argument is **required**.
* `-u` or `--unikraft`: the path of the root folder that contains Unikraft (see below). This argument is **required**.
* `-s` or `--sources`: the path of the application to build as unikernel. This argument is **required**.
* `-m` or `--makefile`: specify a makefile configuration to add to the `makefile.uk`.

### Examples:

```
./tools -p /home/unicore/mini_httpd/mini_httpd -b -w 10
./tools -p /home/unicore/mysql/mysqld -b -w 120 -o "--pid-file=/run/mysqld/mysqld.pid"
./tools -p /usr/sbin/nginx -v -d -b -t home/unicore/tests/test_http.txt
./tools -p /usr/sbin/nginx -w 10 -u /home/unicore/unikraft/ -s /home/unicore/mini_httpd/mini_httpd_src/
./tools -p /home/unicore/temp/sqlite_src/sqlite3 -w 10 -v -u /home/unicore/unikraft/ -s /home/unicore/temp/sqlite_src/ -m /home/unicore/temp/sqlite_src/makefile
```