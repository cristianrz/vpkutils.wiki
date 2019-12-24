# Getting started

## Prerequisites

If you don't already, let's install git:

```
$ sudo apt install git
```

Now, we are ready to install.

## Installation

Download the latest version,

```
$ git clone https://github.com/cristianarbe/osgit.git --depth 1
```

install it

```
$ cd osgit
$ sudo ./install
```

and done!

## Usage

### Adding packages

Let's try to install our first package

```
$ sudo osgit add hello
Updating list of packages... Done
Please specify a version, available versions are:
        hello=2.10-2
```

osgit is complaining that we did not specify a package version. Let's do it now:

```
$ sudo osgit add hello=2.10-2
```

Let's see now whether the package was correctly installed:

```
$ hello
Hello, world!
```

Great, our first package was installed!

We can remove it again with:

```
$ sudo osgit rm hello
```

and see wheter it's installed:

```
$ hello
bash: hello: command not found
```

Which means the package is not installed.


Let's now see more advanced options from osgit.

### Package log

The most important feature about osgit is that it keeps a history about all the changes made to the installed packages. We can view this with:

```
$ git log
c93493f Remove hello
19800bd Add hello=2.10-2
f65dc4d First commit
```

We can see in more detail what each of these commits contain:

```
$ git show c93493f
Added:

Removed:
        hello=2.10-2
```

Let's say we accidentally removed the `hello` package and we actually want to keep it. We can revert that specific commit with:

```
$ osgit revert c93493f
```

Now the commit where we removed the `hello` packages has been reverted. We can check this by, again, doing:

```
$ osgit log 1
2454636 Revert 19800bd
```

Now the log shows our last commit is actually a revert of a previous commit and `hello` is now installed again.


## Rollbacks

osgit includes the rollback feature, which means we can set our installed packages as they were at any point in the past, let's try this feature.

First, we will make a few commits so that we can get rid of them later:

```
$ sudo osgit add tree
$ sudo osgit add youtube-dl
$ sudo osgit add ncdu
```

Let's see our commits:

```
$ osgit log
2454636 Add ncdu
bdbfde4 Add youtube-dl
c93493f Remove hello
2454636 Revert 19800bd
```

Let's now rollback to `2454636`, which will remove `ncdu`, `youtube-dl` and `hello`.

```
$ osgit rollback 2454636
```

This brings the installed packages to same state they were when after we did the `2454636` commit. This is useful when removing packages (and their dependencies) by accident.




