# Introduction

There are several programs available when downloading Siebel GNU Tools. Some of those tools are multi-platform others are for a specific OS.

## Table of contents

* [Compile SRF](#compile-srf)
* [Siebel defrag](#siebel-defrag)
* [Server manager 2](#server-manager-2)
* [Transaction Router Performance reporter](#transaction-router-performance-reporter)
* [Dx reporter](#dx-reporter)
* [Siebel local database dumper](#siebel-local-database-dumper)
* [Detect OS supported by Siebel](#detect-os-supported-by-siebel)
* [Crash Monitor](#crash-monitor)
* [ETL SQL Info](#etl-sql-info)
* [Setup instructions](#setup-instructions)

## Compile SRF

This Windows Powershell 2 script will:

  1. stop the related Windows Services of a Siebel Server
  1. create a backup of a previous SRF
  1. compiled a full new SRF in the language of choice
  1. restart the Siebel services

The script has the following features:

  * uses a external configuration (XML file)
  * can stop/restart an arbitrary number of Windows Services
  * services will be restarted in the reverse order that they were stopped, which means
  * logging with Log4net

The script requires the availability of the log4net.dll file as configured in the XML file. More information about the Log4net project can be found at http://logging.apache.org/log4net/index.html

  * Language code = Windows Powershell version 2
  * Runs at = Any MS Windows version that supports Powershell version 2

## Siebel defrag

This script will stop the Siebel Services in a server and start the `defrag.exe` program to defragment the server disks. Once the defragmentation is finished, the services will be turned on again.

This script is specially useful for Siebel development servers based on MS Windows.

  * Language code = Windows Powershell version 2
  * Runs at = Any MS Windows version that supports Powershell version 2

## Server manager 2

This script is a replacement for the `srvrmgr.exe` command line program: it uses the Windows Crypto API to cryptographic the login and password used to access a given Siebel Enterprise and execute arbitrarily commands. See the [Win32::CryptData](http://search.cpan.org/~lmasara/Win32-CryptData-0.02/CryptData.pm) module for more information about this process. Please check the command line help for more information.

This program is useful to run commands like invoking Workflow Process, an EIM data load or any other command that `srvrmgr.exe` supports meanwhile hiding the authentication information.

  * Language code = Perl.
  * Runs at = Any MS Windows version that supports Perl and Crypto API.

## Transaction Router Performance reporter

When trying to identify performance issues with Siebel Transaction Router, it is possible to change the log levels of the component to generate performance information. This information can lead to huge log files (measured in Mb or even Gb) that are just too hard to have information checked with a common text editor.

This program was created to parse those log files, looking for performance information and generating two line charts:

  1. one with information about time taken to execute tasks in a given timestamp
  1. one with information about the number of operations in a given timestamp

Each point in those charts means the highest value found in that timestamp (not all values will be show in the chart). Here is an example:

When the amount of information is too large to fit in a chart, the program can accept a parameter to show only N highest values found in the log files. Please check the command line help for more information.

Additionally, the program will generate a histogram with the total time expend for each one of the nodes processed in a given time stamp.

With this information, the user can have a hint of when the component started taking too much time to route information and/or have too much operations to execute and compare with measures taken from the servers (like CPU, memory and network usage by time).

If the generated graphics are not enough for the analysis, the program has an additional command line option `--export` that will create two CSV files with all the times and operations data found in the log files. Additionally, the program will include the Total Time and TS Time from the operations information in the times CSV file.

With those files is just a matter to import the CSV in your preferred program like Microsoft Excel or [R](http://www.r-project.org/) and generate the graphics in any way you need. Below is an example using R:

![histogram in R](https://github.com/glasswalk3r/siebel-gnu-tools/wiki/images/histogram.jpg)

**Caution:** beware of new line characters differences between different operational systems! For example, if the log file were generated in a Microsoft Windows, they will have CRLF to define new lines. In any other UNIX the new lines are identified by LF only. While Perl can identify which line character identifies a new line in the operational system it is being executed, `perl_txnrouter` will not note those differences and the results generated might contain errors. Be sure to convert those new line characters before processing the logs!

  * Language code = Perl
  * Runs at = any OS that supports Perl

## Dx reporter

Unfortunately some bad users of Siebel Remote do not synchronize their client at regular times (for example, once in a day). Some of those users can get weeks or even months to do that, which is bad for everybody since:

  * the Siebel Remote user will take an unnecessary long time to download all the DX files (depending on several conditions, it will be faster to re-extract a new local database).
  * if the file system used in the Siebel Remote Server is NTFS, the operational system (and thus Siebel itself) will suffer to deal with all the DX files due NTFS fragmentation of folder's index information (more details [here](http://stackoverflow.com/questions/197162/ntfs-performance-and-large-volumes-of-files-and-directories).)
  * waste of Siebel Server file system storage space.

The Dx reporter helps with that: this Powershell will connect to the Siebel database with OLEDB, create a list of all active nodes in the Siebel Remote and counting how many DX files are waiting in the _outbox_ folder be synchronized, generating a spreadsheet like window (or just plain text) as a report with the node name, user associated, primary held position, last synchronization session and the total amount of DX files read. Here is an example of report:

![DX download report](https://github.com/glasswalk3r/siebel-gnu-tools/wiki/images/dx_reporter.png)

Dx Reporter is capable to count the DX files in parallel (see the command line option `-maxThreads` for more information), speeding up the process as much is possible to create the report. Here is a screen-shot as example for limiting the program to use only 10 current "threads":

![Running the program with "threads"](https://github.com/glasswalk3r/siebel-gnu-tools/wiki/images/dx_report_threads.png)

  * Language code = Windows Powershell version 2
  * Runs at = Any MS Windows version that supports Powershell version 2

## Siebel local database dumper

This tool enables copying a Siebel local database (a SQL Anywhere database) content to a SQLite database file.

All content (schema, indexes and data) is converted and recreated at the SQLite database.

This is very useful if you need to have the data available in other platforms than those supported by Siebel or don't have the proper driver (and license) of Sybase SQL Anywhere. Besides that, installing SQLite is much more easier than SQL Anywhere nowadays.

Here is an screen-shot of the tool in action:

![Local database dump example](https://github.com/glasswalk3r/siebel-gnu-tools/wiki/images/db_dumper.png)

The program just asks for some command lines parameters (see -h for online help) and starts doing the process. The copy occurs generally very fast. As an example, the author was able to dump a Siebel local database to a SQLite in ~760 seconds by using a Dell notebook with the following configuration:
  * Intel Core i5-3360 2.80Ghz
  * 3,4Gb memory
  * Windows 7 Enterprise Service pack 1
  * McCafee Endpoint Encryption (total)

Considering that Endpoint Encryption is really an I/O performance hog, the copy occurs very fast.

You can read more implementations details of Siebel local database dumper at [my blog](http://slashlogging.blogspot.com/2013/04/improving-bulk-inserts-on-sqlite.html).

* Language code = Perl
* Runs at = any operation system that supports Perl

## Detect OS supported by Siebel

This is a generic Perl module that is useful for developers that want to publish any code intended to work with Siebel CRM system.

By simply importing this module in your Perl code, it will check if the running system is one of those OS supported by Siebel (versions will not be checked at this time).

This is quite useful to validate software configuration and if the author wants to make the code available at [CPAN](http://search.cpan.org).

Devel::AssertOS::OSFeatures::SupportsSiebel is also available at [Comprehensive Perl Archive Network](http://search.cpan.org) (CPAN) as well.

* Language code = Perl
* Runs at = any operation system that supports Perl

## Crash Monitor ##

`crash_monitor` is a Python (2.x compatible) program to search for Siebel Server crash files and generate a report to help to identify the problem

If any is found, it will execute all the require steps to retrieve information from the core dumps, FDR, crash file and related log files to generate a complete report about the crash. A summary is also generated as a JSON to STDOUT. Here is an example of the output (two crashes identified):

```javascript
{
	18192 : {
		'core' : {
			'last_mod' : '2016-09-08 17:46:08',
			'executable' : 'siebprocmw',
			'size' : 211382272,
			'generated_by' : 'SIGABRT',
			'filename' : 'core.18192'
		},
		'fdr' : {
			'last_mod' : '2016-09-08 17:46:07',
			'size' : 5000032,
			'filename' : 'T201609081518_P018192.fdr'
		},
		'thread' : '-247841904'
	},
	28019 : {
		'core' : {
			'last_mod' : '2016-09-09 22:40:22',
			'executable' : 'siebmtshmw',
			'size' : 356610048,
			'generated_by' : 'SIGABRT',
			'filename' : 'core.28019'
		},
		'fdr' : {
			'last_mod' : '2016-09-09 22:40:22',
			'size' : 5000032,
			'filename' : 'T201609092237_P028019.fdr'
		},
		'thread' : '-171263680'
	}
}
```
The core and FDR files might be removed right after (see the configuration file) the analysis is complete.

This script will work on Linux only. It is expected that the `gdb` program (to extract the core dumps backtrace) and the `iniparse` (available as RPM package on RedHat, CentOS and Oracle Enterprise Linux) Python module are installed.

The script crash_monitor has also an on-line documentation. You can check it with:

```
pydoc crash_monitor
```

To generate HTML documentation for this module issue the command:

```
pydoc -w crash_monitor
```
* Language code = Python
* Runs at = Linux with Python 2.x installed

## ETL SQL Info

Tired of copying and pasting information about the format of columns/fields used in a given ETL process from/to a relational database?

Well, go ahead and give a try to this little program: paste your `SELECT` statement and get back all the details you (probably) need without a sweat.

![sample image](https://user-images.githubusercontent.com/3854915/28749998-6e78be3c-74b1-11e7-8abc-57f692346de8.png)

Which database does it work? Well, any that is supported by the powerful [DBI](https://metacpan.org/pod/DBI)!

* Language code = Perl
* Runs at = any OS that supports Perl and wxWidgets

# Setup instructions

For Powershell programs, just unpacking the tarball will be enough. You should have Powershell already installed by default nowadays on MS Windows. Windows Powershell version 2 can be downloaded from http://www.microsoft.com/en-us/download/.

For Perl programs, it can be download from http://www.perl.org/get.html. 

Python can be downloaded from http://www.python.org.

## Perl programs

The Perl program have modules dependencies that must be resolved before the programs can be executed. There are several ways to install Perl modules:

  1. executing the Makefile.PL
  1. using CPAN shell
  1. using PPM (for ActivePerl only)
  1. resolving the dependencies manually

The last method should be the most complicated one, since a module dependency could have more dependencies by it own, leading to even more dependencies to resolve. The methods 2 and 3 should be the preferred ones. For instructions to run then, please check the corresponding documentation of the Perl distribution chosen.

Method 1 involves executing:

```
perl Makefile.PL
make
make install
```

This requires having the make program (or any other compatible program like `nmake`) to read the Makefile generated by Makefile.PL. The CPAN shell has an interesting feature to execute those steps automatically, even resolving the dependencies as necessary. See http://search.cpan.org/~andk/CPAN-1.9800/lib/CPAN.pm#Integrating_local_directories for more information.

Strawberry Perl already comes with a make program available (`dmake`), so it is highly recommended.