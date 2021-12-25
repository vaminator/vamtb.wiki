Vam Tool Box

VamTB is a console script to help in several tasks around the amazing [Virt-a-Mate](https://virtamate.com) software.

---
---
# Installation
---
## Pre-requisites

You will also need *windows terminal*. Install it.

---
## From source code

*Python*:

Download the latest one from *Stable Releases* [here](https://www.python.org/downloads/windows/)

The simplest is to use the *Windows installer (64-bit)*.

*VamTB*:

Download vamtb last stable source available [here](https://github.com/vaminator/vamtb/archive/refs/heads/master.zip). Unzip it to where you want to run vamtb.

Open windows terminal and go to the directory where you unzipped vamtb (enter *d:* and then *cd d:\vamtb* for example)

*Build:*

In the terminal type
```
python setup.py install
```

*Check* vamtb is installed:
```
vtb
````

---

## Binaries

No binary release is planned currently.

Later you might find recent binaries in [releases](https://github.com/vaminator/vamtb/releases).


---
## Keep up-to-date with latest releases or development

If you want to keep up to date, you can download [git](https://git-scm.com/download/win) and choose *64-bit Git for Windows Setup*.

---
---
## General help

Once you installed vamtb, you can use several functions from organising your vars collection or checking your vars. 

You can also get information from vars and their dependencies or even plot them. 

For more advance use, you can dedup files within vars, generate thumbs, upload vars, ..

---

To run vamtb, you always have to open windows terminal and go to the directory where vamtb is and run vtb options command exactly in that order.

You can get help for a specific command like this

```
D:\vamtb>vtb dbscan --help
Usage: vamtb.py dbscan [OPTIONS]

  Scan vars and store props in db.

  vamtb [-vv] [-a] [-p] [-f <file pattern> ] dbscan

  -p: Display progress bar (only when not using -v)

  -a: Do not confirm, always answer yes (will overwrite DB with new content)

Options:
  --help  Show this message and exit.
```
At any time, you can use -v to have some feedback on the process. Use -vv for much more information. 

You can combine options:
```
vtb -v -a -f Community.Creation.1 dbscan
```
can be written shorter with
```
vtb -vaf Community.Creation.1 dbscan
```
---
*File filters:*

You can either ask vamtb to operate on your whole collection but you can also restrict to some file(s) for most operations, here is an example with the dbscan command:

This will update the database for all vars:
```
vtb -p dbscan
```

This will update the database for only one var :
```
vtb -pf Community.Creation.1 dbscan
```

This will update the database for vars starting with Community (use %) :
```
vtb -pf Community.% dbscan
```

# Use cases

---

## VAR collection handling

*Check:*

Check vars for full consistency. This is very slow as it will check all files in the collection and checks every file from every vars to detect any corruption:

```
vtb -p checkvars 
```

Remember that you can also do:
```
vtb -v checkvars 
```

This can be usefull to detect non-var format or any var badly downloaded.

*Create database from vars:*

This will create fast database from your vars collection. All files are also checked during the process to detect any corruption. It can take 30mn up to several hours.
```
vtb -p dbscan
```
Remember to run that often to update the database to keep it inline with your collection. It doesn't care where the files are under AddonPackages.

*Organize vars with subdir organisation*

This will move each vars to their own *creator* subdirectory. Your content is better organised and VaM handles that without a problem.

```
vtb -v sortvar
```
Note that if a file with same name exists in the subdirectory and files are different, it will refuse to overwrite it. Its up to you to remove the unwanted file.

*Get stats*

Get short stats on your vars per creator:
```
vtb statsvar
```

---

## Dependency

*Print dependencies:*
Print dependency of your vars
```
vtb -f Community.Creation.1 printdep
```
Print minimum dependency list of your vars, not using possibly wrong dependency list (for vars created using a bloated vam installation, this makes a difference)
```
vtb -f Community.Creation.1 printrealdep
```

*Check dependencies:**
You can also check dependencies and move vars missing deps to a specific directory (called 00dep which you can move out of your collection)
```
vtb -vf Community.Creation.1 checkdeps
```
This is a recursive: it will check that dependencies of dependencies are present, etc..

If you created a database with dbscan, you can add the -b option to use the database for much faster results:
```
vtb -vbf Community.Creation.1 checkdeps
```

*Plot dependencies:*

You can get a dependency graph of a var with information on size, license and wether or not you have the dependency:

```
vtb -f Community.Creation.1 graph
```
It's pretty cool.

---

## Information on vars

Dump meta.json file:
```
vtb -f Community.Creation.1 dump
```

Get info on var:
This will return status of each files inside the var and its compressed size:
```
vtb -f Community.Creation.1 dump
```

Get duplication info on var:

Check how many files from that var has duplicates in other vars:

```
vtb -f Community.Creation.1 dupinfo
```
---

## Uploading

You can upload to Internet Archive and Anonfiles (requires a login)

Internet archive:
```
vtb -f Community.Creation.1 ia
```

Anonfiles:
```
vtb -f Community.Creation.1 anon
```

Multiple upload will upload to all of them:
```
vtb -f Community.Creation.1 multiup
```

---

## Database and deduplication
This is advance use. You will need to have the vars you consider reference as declared as REFERENCE.

Some creators are already declared as such.

```
vtb -f Community.Creation.1 reref
```
It will guide you through the process and ask you for every proposed modification. If the var is modified, vamtb will create a backup of the original, named *var.orig* in the same directory. 

---
---

# Workflow

A typical workflow should be:

  * Dwnload var
  * Sort it with _sortvar_ . This will ensure you don't have a file with similar name.
  * Check it with _check_vars_
  * List dependencies with _printrealdep_ vs _printdep_
  * Add it to the database with _dbscan_
  * Dedup with _reref_
  * If you want it to be a reference var (var which is used to dedup), set columns as ISREF to true

  * Erase it from database with _dbdel_. Manually remove the var.

---
---

Wiki to be continued... other features not yet documented:
* Packing of vars for several source (currently on branch temp, not yet merged)
* Mass creation of vars from a subtree of resources (currently on branch temp, not yet merged)
* Thumbnail generation from vars (currently on branch temp, not yet merged)
