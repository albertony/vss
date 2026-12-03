# ShadowRun

ShadowRun is a utility based on Microsoft's feature packed open source utility Vshadow, but focused on a
single very specific feature: The creation of temporary read-only shadow copy and running of a specified
utility that can work on this, before everything is automatically cleaned up.

**Download pre-built binary ShadowRun.exe from root repository vss releases: [vss/releases](https://github.com/albertony/vss/releases/)**

**Requirements:** Windows 8 or newer, administrator privileges, and 64-bit (x64) Windows for the
pre-built binary, see [requirements](#requirements).

See [root repository vss](../README.md) for background information about Volume Shadow Copy Service (also known
as Volume Snapshot Service, VSS for short).

Following is some write-up on motivation, and the process of trying to get VShadow to work satisfactorily.

**If you are familiar with, or don't care about, the background story, jump right to the description of features: [Introducing ShadowRun](#introducing-shadowrun).**

## Motivation

I use [Rclone](https://github.com/rclone/rclone) ("rsync for cloud storage") to encrypt and upload
files to my cloud storage provider. Rclone is a cross-platform command line program to sync files and
directories to and from different cloud storage providers. Very flexible, robust and easy to use,
highly recommended!

When uploading a very large file produced by a different application running in the background, it may
happen that before the upload completes the original file is modified, which could break the upload,
or the program wanting to write to the original file fails because the file is locked.

A similar case can occur when uploading a set of smaller files, for example if you have a larger directory
with different files related to each other. If the directory is written to while the upload
is executing, perhaps the upload of each individual file completes successfully, but the "version"
of the files may be different as some were updated during the upload while others were not.
If you have control over when the files are going to be modified, and when the upload is going to
read them, you can avoid this. But if the upload takes a long time, and you have to suspend
other activities to avoid modifying the files, then this may become a problem.

If we could make use of VSS in this scenario, we could create a temporary read-only snapshot
of the hard drive (a logical drive, often referred to as a volume), known as a shadow copy
(I will throughout this readme probably use different terms for the same thing; snapshot, image,
shadow copy, etc), and then run the upload from that snapshot instead of the "live" system.
Because then:

- The files (in the snapshot) will never be modified during the upload.
- Locks that other programs hold on the original files do not apply to the files in the snapshot.

Following [below](#using-vshadow) is a description of how you can use the original vshadow utility
to [achieve this](#using-vshadow-with-rclone). Further down this site I [introduce](#introducing-shadowrun)
my own ShadowRun application where I have added improvements that make the [solution](#using-shadowrun-with-rclone)
easier, more flexible, and more robust.

## Using VShadow

The vshadow utility from Microsoft can be used to integrate external utilities like rclone
with VSS. It is not an entirely straightforward process, nor a very elegant solution, but
it will most likely get you to a solution that you can live with. The following section
describes how you can do this, and some of the issues and downsides that led me to create
my own ShadowRun utility with additional features.

See main [readme](../README.md) at the root of this repository,
and the [readme](../vshadow/README.md) from the
original source code for a description of vshadow.

Vshadow by default creates a temporary read-only snapshot that will be destroyed immediately when
the program completes. Sounds kind of useless? Well, it also has the command-line argument `-exec`
where you can specify an executable, which will often be a batch script, that it should run before
returning. This executable will then be able to access the temporary snapshot. The snapshot is
identified with a GUID and lives inside Windows as a kind of hidden hard disk volume device. So how
can the executable find it? Well, there is a third command-line argument, `-script`,
where you can name a batch script that vshadow will write a set of environment variables into,
identifying the snapshot. The generated script is a valid batch script containing `SET` statements,
so if you specify a batch script in the `-exec` argument, it can include a `CALL` statement
referencing the generated file named according to `-script`. Now evaluating environment variable
`%SHADOW_DEVICE_1%` in your `-exec` script will return the device name of the temporary snapshot!
So then we are close, but the last challenge is how to actually access the shadow device. Most
regular file commands and programs cannot access it by the device name directly! Some do actually:
COPY can be used to copy a file directly using `copy %SHADOW_DEVICE_1%\somefile.txt C:\somefile_bak.txt`,
but DIR does not work etc so you will probably not get to do what you want. Luckily the built-in
`MKLINK` utility is able to create a directory symbolic link with the snapshot device as target,
and then you can "mount" it to a regular directory path on your C: drive.

One tip to test out your command step by step is to add `PAUSE` statements in the batch
script specified to the `-exec` option. Then vshadow will suspend during execution
until you press a key, and you can e.g. use another Command Prompt instance to interact with
the temporary snapshot.

Another trick to test this out interactively is to specify a "blocking" command in the `-exec`
argument. For example, if you specify `notepad.exe` then after vshadow has created the
snapshot it starts the regular Notepad application and then waits for it to exit before
cleaning up the snapshot! So now you can just leave the notepad window open, start another
Command Prompt and access the snapshot. When you are done you just close the Notepad Window,
and the snapshot is gone.

```console
vshadow.exe -nw -script=setvars.cmd -exec=C:\Windows\System32\notepad.exe C:
```

Instead of notepad, you can also start a new instance of the "Command Interpreter".
Then vshadow will start a new command prompt inside the one you started vshadow
from, so it appears as if vshadow has just suspended and you can interact with
the command prompt. Now to resume vshadow, to let it clean up (remove the snapshot)
you type `exit` to get out of the "inner" command prompt.

```console
vshadow.exe -nw -script=setvars.cmd -exec=C:\Windows\System32\cmd.exe C:
```

Another alternative is to make the snapshot "persistent", by adding the `-p` option. Then
it will not be removed automatically when vshadow command has completed, it will
even persist across restarts, so you can play around with it as long as you want.

Create it:

```console
vshadow.exe -p -nw -script=setvars.cmd C:
```

Load the generated script containing environment variables:

```console
setvars.cmd
```

Mount it:

```console
vshadow -el=%SHADOW_ID_1%,T:
```

Remove it:

```console
vshadow -ds=%SHADOW_ID_1%
```

### Using VShadow with Rclone

Let's say that we want to sync a directory `C:\Data\` to the cloud. Using rclone you would normally
execute `rclone sync C:\Data\ remote:Data`. To make this command read source files from a VSS snapshot,
you can create a batch script with the following content:

```bat
rem Load the variables from a temporary script generated by vshadow.exe
call "%~dp0setvars.cmd" || exit /b 1

rem Create the symbolic link to the snapshot (the backslash after SHADOW_DEVICE_1 is important!)
mklink /d C:\Snapshot\ %SHADOW_DEVICE_1%\ || exit /b 1

rem Execute rclone with the source C:\Snapshot\Data containing a snapshot of C:\Data
rclone sync C:\Snapshot\Data\ remote:Data

rem Delete the symbolic link
rmdir C:\Snapshot\

rem Delete the temporary file created by vshadow.exe
del "%~dp0setvars.cmd"
```

If you save this script as `exec.cmd` you could now execute the following command from the same
directory:

```console
vshadow.exe -nw -script=setvars.cmd -exec=exec.cmd C:
```

Or, if you want a single-click solution; create a second batch script in the same directory,
which executes this command - but with full paths of both file references to avoid issues with
changing working directory:

```console
vshadow.exe -nw -script="%~dp0setvars.cmd" -exec="%~dp0exec.cmd" C:
```

When the vshadow.exe command is executed, possibly from your single-click wrapper script, it will:

1. Create an instant read-only snapshot of your `C:` drive. It uses the command line argument `-nw`
   ("no writers"), to skip notifying applications and waiting for them to finish any ongoing
   operations, making the snapshot instant and so-called "crash-consistent" rather than
   "application-consistent".
2. Generate a file named `setvars.cmd` containing variables identifying the snapshot created.
3. Execute `exec.cmd`, which will:
    1. Load variables from `setvars.cmd`.
    2. Mount (symbolic link) the snapshot identified by the loaded variables.
    3. Execute the rclone command to sync from the snapshot.
    4. Unmount the snapshot (delete the symbolic link).
    5. Delete the generated `setvars.cmd` file.
4. Delete the snapshot.

#### Additional comments

Clarifications:

- Vshadow must be run with administrator privileges, so with UAC enabled you must start `vshadow.exe` or
  the wrapper script using the "Run as administrator" option.
- The path `C:\Snapshot\` is a temporary symbolic link only accessible while exec.cmd is running, you will see
it in Windows Explorer until the sync is completed. But the directory is read-only.
- The contents of `C:\Snapshot\` that rclone sees, is a mirror image of `C:\`, meaning there will be a
directory `C:\Snapshot\Program Files` mirroring `C:\Program Files` etc. If this is confusing, read
about improvements below.
- Upon successful return vshadow will print message "Snapshot creation done.". This just means everything
went well: It created the snapshot AND executed our script AND the snapshot was automatically deleted.
Upon failure it will print message "Aborting the backup..." but this does not mean anything, because there
is no backup to abort so it is not skipping anything that it would else do on a successful run
(see [source1](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/util.h#L692-L697),
[source2](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/shadow.cpp#L881-L910)
and [source3](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/create.cpp#L154-L157) for proof).

About error handling and robustness:

- Wherever the batch scripts are referenced, we prefix their names with `%~dp0` to make absolute paths
assuming they are in the same directory as the script they are referenced from, and surrounding with double
quotes in case there are spaces in the path. This will prevent any surprises when running from different
working directories, e.g. "Run as administrator" is notorious for always setting working directory to `C:\Windows\System32`.
- The mklink command returns error when the link path (`C:\Snapshot\`) already exists, and this is important to
handle. If we let the script just continue, rclone will try to sync a subfolder named data (`C:\Snapshot\Data`).
If this does not exist then rclone will just abort with error, so that is ok. Worse if this path does exist,
then rclone will actually sync it. What is normally expected in `C:\Snapshot\Data` is a snapshot of `C:\Data`.
In worst case this has previously been successfully synced to `remote:Data`, and after the last sync this new
folder `C:\Snapshot\Data` has been created with content that is not at all similar to what is in `C:\Data`.
The result is that the current sync will end up deleting everything from `remote:Data` and upload whatever is in
`C:\Snapshot\Data`. A lot of "ifs" here, perhaps a bit paranoid to expect it, but unless the link path is
very carefully chosen it could happen.
- The mklink command does not verify the link target, so even if the variable `%SHADOW_DEVICE_1%` contains an invalid
value or for some reason is empty, the mklink command will succeed. The following rclone sync command using the
link as source will then simply fail (`Failed to sync: directory not found`), so this is ok.

### Improvements

It may be confusing that `C:\Snapshot\` is a mirror image of `C:\`, and when referring `C:\Snapshot\Data` it is
a mirror of `C:\Data`. When writing more complex scripts this confusion may easily lead to bugs. You may find
it less confusing if you create an alias `T:` that you can use when referring to the snapshot. This can easily
be done using the built-in `SUBST` command: Add `subst T: C:\` (error handling discussed later) before the
`rclone sync` command and `subst T: /d` after, and change the sync command to use `T:` instead
of `C:`: `rclone sync T:\Snapshot\Data\ remote:Data`.

Instead of just making `T:` an alias to the entire `C:` drive, you can make it an alias directly into the
snapshot image at `C:\Snapshot\`. Then the paths on `C:` you would normally use with rclone directly without vss,
now become identical when used on the snapshot `T:`. This may be even less confusing: `T:` is now the image of
`C:`.  This has the additional benefit of not increasing the path lengths of the source paths that rclone gets
to work with, in case that could hit some limit.

Proper error handling is still recommended, early abort when any of the commands fail. In addition to the original
example we now have an additional `subst` command that we must consider. It is the same situation with `subst` as
with the `mklink` command, as discussed above: If we let the script just continue if the drive already is in use,
rclone will sync whatever is on it with potential destructive effect on existing data at the destination. We now
perform the same mklink command as before and then subst, but if subst fail we should not just abort but first
delete the link created by mklink. This makes the script code a bit more complex.

Another improvement is to return a proper exit code (`ERRORLEVEL`). The `vshadow.exe` utility will check the
exit code from the `-exec` script it executes, and if the script returns nonzero then `vshadow.exe` will also
return a non-zero exit code (but not the one returned by the script, see below), which you then can check from
the top level script (if it is a bit more complex than our single-click wrapper script).

The resulting version of `exec.cmd` can be something like this:

```bat
setlocal enabledelayedexpansion
call "%~dp0setvars.cmd" || set exit_code=!errorlevel!&&goto end
mklink /d C:\Snapshot\ %SHADOW_DEVICE_1%\ || set exit_code=!errorlevel!&&goto end
subst T: C:\Snapshot\ || set exit_code=!errorlevel!&&goto remove_link
rclone sync T:\Data\ remote:Data
set exit_code=%errorlevel%
subst T: /d
:remove_link
rmdir C:\Snapshot\
:end
del "%~dp0setvars.cmd"
exit /b %exit_code%
```

If everything goes fine until the rclone command, then the exit code from rclone is what will be returned.
If the removal of virtual drive (`subst T: /d`) and directory symbolic link (`rmdir C:\Snapshot\`) fails it is
just ignored. This will lead to the drive/directory being left accessible after the script has completed, and
if you run the script again it will abort with error because the path/drive is already in use. You could add
a check of the result from these two commands too. For example just write an additional warning
(append `||echo WARNING: Manual cleanup required`), or also set the exit code if any of these fails
(append `||set exit_code=!errorlevel!&&echo WARNING: Manual cleanup required`), depending if you see this
as something that should be reported as an error or since the rclone command passed you consider it more of
a success.

### Alternative variants

An alternative to using the SUBST command to create an alias, is to create a network share that you access
via localhost. This can be done by replacing the `rclone sync C:\Snapshot\Data\ remote:Data` line with something
like this (could be extended with similar error handling as above):

```bat
net share Snapshot=C:\Snapshot
rclone sync \\localhost\Snapshot\Data\ remote:Data
net share Snapshot /delete
```

A rather different approach could be to create the snapshot as a persistent one, using the `-p` option, as
described in [Using VShadow](#using-vshadow). Then our `-exec` script could actually execute vshadow again
to let it perform the mounting, using the `-el` or `-er` option. You would have to explicitly delete
the snapshot again by executing vshadow again, using the `-ds` option. Perhaps it would be possible to
run the command to remove snapshot from the `-exec` script? I haven't tried this.

### Exit codes

Exit codes from vshadow.exe:

- 0 - Success
- 1 - Object not found
- 2 - Runtime Error
- 3 - Memory allocation error

(<https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/shadow.cpp#L28-L34>)

Exit codes from rclone.exe:

- 0 - success
- 1 - Syntax or usage error
- 2 - Error not otherwise categorised
- 3 - Directory not found
- 4 - File not found
- 5 - Temporary error (one that more retries might fix) (Retry errors)
- 6 - Less serious errors (like 461 errors from dropbox) (NoRetry errors)
- 7 - Fatal error (one that more retries won’t fix, like account suspended) (Fatal errors)
- 8 - Transfer exceeded - limit set by --max-transfer reached

(<https://rclone.org/docs/#list-of-exit-codes>)

## Introducing ShadowRun

To repeat myself from the introduction: ShadowRun is a utility based on Microsoft's feature packed
open source utility Vshadow, but focused on a single very specific feature: The creation of
temporary read-only shadow copy and running of a specified utility that can work on this,
before everything is automatically cleaned up.

The shadow copy is created as a so-called auto-release shadow copy, which Windows deletes
automatically when ShadowRun exits, even if ShadowRun should crash or be killed. It is therefore
never left behind, using disk space, as can happen with persistent shadow copies, such as those
created with vshadow's `-p` option, or with the [WMI](../README.md#wmi)
approach described in the root readme. (If ShadowRun is killed while shadow copies are mounted
with option `-mount`, described below, the drive letters may be left behind until you log off,
but they no longer give access to anything.)

ShadowRun always creates shadow copies without involving VSS writers, the same as vshadow's `-nw`
option. This makes them quick to create, but crash-consistent rather than application-consistent:
Applications are not asked to bring their files into a consistent state first, so a file that is
being written when the shadow copy is created is captured in that state, as after a sudden power
loss.

Note also that Windows may delete the shadow copy before the command has finished, if the shadow
copy storage cannot grow fast enough to keep up with changes to the volume, typically under heavy
write activity. The command will then typically fail with read errors, and the System event log
will contain an event 25 from volsnap, saying that the shadow copies were deleted because the
shadow copy storage could not grow in time.

### Requirements

ShadowRun requires Windows 8 or newer, and the pre-built binary is for 64-bit (x64) Windows, see
[build configuration](#build-configuration).

ShadowRun must be run with administrator privileges. With User Account Control (UAC) enabled, this
means it must run elevated: Start it from a Command Prompt started with "Run as administrator", or
use "Run as administrator" on a batch script that runs it. For a scheduled task, check "Run with
highest privileges". Without this, ShadowRun fails with an error like:

```text
ERROR: COM call CreateVssBackupComponents(&m_pVssObject) failed!
- Returned HRESULT = 0x80070005
- Error text: Access is denied.
- Please re-run ShadowRun.exe with the -log-level=trace option to get more details
```

Running elevated also affects the visibility of drive letters mounted with `-mount`, see
[automatically mounting](#automatically-mounting).

### Volumes

As with vshadow, the volumes to create shadow copies of are specified after all the options
(and before `--`, if used). VSS always creates shadow copies of entire volumes, so you must
specify a volume, either by its drive letter, e.g. `C:` or `C:\`, by a folder where it is
mounted (a mounted folder, also known as a volume mount point), or by its volume GUID path,
e.g. `\\?\Volume{...}\`. A regular folder, such as `C:\Data`, is not accepted (except on a
Cluster Shared Volume, where it is resolved to the volume containing it). To work on a specific
folder, specify the volume containing it, and refer to the folder within the shadow copy, e.g.
as `%SHADOW_DRIVE_1%\Data` when using [automatic mounting](#automatically-mounting).

You can specify multiple volumes. The shadow copies of all of them are then created at the same
point in time, as a single shadow copy set, and they are numbered in the order the volumes are
specified, as in `SHADOW_DRIVE_1`, `SHADOW_DRIVE_2` and so on.

You can also specify a network share, as a UNC path such as `\\server\share`. A mapped network
drive letter is not accepted, so use the UNC path instead. ShadowRun will then create a shadow
copy of the share on the file server, using Microsoft's
[VSS for SMB File Shares](https://learn.microsoft.com/archive/blogs/clausjor/vss-for-smb-file-shares)
feature, which requires that the file server runs Windows Server 2012 or newer, with the
File Server VSS Agent Service role service installed. The shadow copy is made available as a
temporary share on the file server, and the `SHADOW_DEVICE_n` variable contains its UNC path,
such as `\\server\share@{GUID}`.

### Accessing the shadow copy

A shadow copy is a separate, read-only volume. Windows identifies it by a device path such as
`\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy5`, which ShadowRun prints when the shadow copy has
been created:

```text
Created shadow copy of C:\ as \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy5
```

With option `-env`, the executed command gets the device path in environment variable
`SHADOW_DEVICE_1` (`SHADOW_DEVICE_2` for the second volume, and so on), see
[setting process environment variables](#setting-process-environment-variables). Only some
programs can use a device path directly, so the easiest is to let ShadowRun mount the shadow copy
on a drive letter, which is then in `SHADOW_DRIVE_1`, see [automatically mounting](#automatically-mounting).
Alternatively, you can create a directory symbolic link to the device path, with a trailing
backslash:

```console
mklink /d C:\Snapshot \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy5\
```

Remove the link again (`rmdir C:\Snapshot`) before ShadowRun finishes, since the shadow copy is
deleted then. To look at the shadow copy yourself, use option `-wait`, and work from a Command
Prompt started with "Run as administrator", see [improved wait option](#improved-wait-option).

Note that the `\\?\Volume{...}` path that ShadowRun prints in the line "Adding C:\ (...) to the
shadow set" is the original volume, not the shadow copy: A link to it gives access to the live,
writable files. Since a shadow copy is read-only, a simple check is to try creating a folder in
it: If that works, you are not in the shadow copy.

### Added features

#### Setting process environment variables

Support for setting environment variables directly into the process instead of having
to go via generated batch file containing `SET` statements, given by the `-script` option.
This makes it easier to execute other applications directly using the `-exec` option,
instead of always having to go via a batch script (or parse the file content) to be
able to find the snapshot information.

Added option: `-env`

#### Automatically mounting

Support for automatically mounting the created shadow copies so that they are accessible
from a drive letter. The drive letters used are set in new environment variables SHADOW_DRIVE_n.
The default is to use the first available drive letter, but you can also specify which drive
letters to use, with option `-drive`, which implies `-mount`. The value is one drive letter per
volume, without colon, in the same order as the volumes are specified: `-drive=T` mounts the
shadow copy of a single volume as `T:`, and `-drive=TU` mounts the shadow copies of two volumes
as `T:` and `U:`. Volumes without a specified drive letter get the first available one. If a
specified drive letter is already in use, ShadowRun aborts with an error, so that the executed
command will never work on something other than the shadow copy.

The snapshots are mounted as named device objects, so-called
[MS-DOS device](https://learn.microsoft.com/windows-hardware/drivers/kernel/introduction-to-ms-dos-device-names),
which essentially is a user mode symbolic link in Windows' Object Manager component,
to the device object representing the snapshot. What it means, is that most applications
will get to the snapshot device through a regular drive letter, and be able to access it
like a regular hard drive. The built-in command line utility `subst` does the same thing.
These symbolic links (drive letters) are normally only visible within the logon session they were
created in, and will be gone after logoff or restart if not explicitly deleted before that. Note
that this usually means they are hidden not only from other users, but also from your own regular
applications: ShadowRun must be run with administrator privileges, and with User Account Control
(UAC) enabled, an elevated ("Run as administrator") process runs in a different logon session than
your regular, non-elevated, applications such as Windows Explorer. The drive letters are therefore
only visible to other elevated processes, such as the command executed by ShadowRun, or a Command
Prompt started with "Run as administrator".
This is a good match for the use in this application, where the device we are mounting is
only existing while the application is running, and only intended to be used by this application.

Added options: `-mount` and `-drive`

#### Additional environment variables

In addition to SHADOW_DRIVE_n mentioned above, there is also a new variable SHADOW_SET_COUNT that
can be used to easily loop on the other SHADOW variables, while avoiding reading any variables
that for some reason were inherited from the parent environment, for index numbers not part of
the current run.

#### Arguments to the executed command

Command line arguments to the exec command can be specified. The main executable must be specified
with the `-exec` option as before, but any command arguments can now be specified with `-arg=value`,
which can be repeated. If number of arguments is large then this quickly makes the command line quite
daunting, so an alternative method is to specify all arguments to shadowrun, then add a special `--`
delimiter, and then specify arguments that will be passed directly to the command as you would write them
when executing it directly.

Note that the value of the `-exec` option must be the path of an existing file, including the file
extension, e.g. `.exe` or `.cmd`. ShadowRun does not search the directories in the `PATH` environment
variable, as the Command Prompt does, so `-exec=rclone.exe` only works if `rclone.exe` is in the
current directory. It is therefore best to always specify the full path, e.g.
`-exec=C:\Tools\Rclone\rclone.exe`, especially when running from a script started with
"Run as administrator", which sets the current directory to `C:\Windows\System32`.

Added options: `-arg` and `--`

##### Environment variable expansion

Shadowrun basically just calls the `CreateProcess` Windows API function to execute the
command specified with `-exec` (and any arguments). When running the Command Shell, `cmd.exe`,
it will automatically expand environment variable references, which means you can run something
like this (the `-nq` option will be explained in next chapter, about [quoting feature](#quoting)):

```console
shadowrun.exe -env -mount -wait -nq -exec=C:\Windows\System32\cmd.exe C: -- /C dir %SHADOW_DRIVE_1%
```

Most other applications will not expand environment variables, though. For example Notepad
will not, which means something like this would not work:

```console
shadowrun.exe -env -mount -exec=C:\Windows\notepad.exe c: -- %SHADOW_DRIVE_1%\readme.txt
```

Shadowrun will therefore automatically expand any environment variable references within
arguments specified with `-arg` or after `--`, using the `ExpandEnvironmentStrings` Windows
API function, before supplying the result to the `CreateProcess` call. This means the
example above with notepad will actually work (assuming the file exists). In case this
is not desired, e.g. you want to supply an actual string in format `%name%` to the
executable, you can add arguments `-ne` or `-no-expand` to disable the variable expansion.

For this to work, the references must reach ShadowRun unexpanded. That is the case when you run
ShadowRun from an interactive Command Prompt or from PowerShell, but in a batch script you must
write `%%SHADOW_DRIVE_1%%`, see [running ShadowRun from a batch script](#running-shadowrun-from-a-batch-script).

Added options: `-ne` and `-no-expand`

##### Quoting

The default behavior is to ensure all arguments are surrounded by double quotes when the command
is executed. This means that in most cases you don't have to do anything special, just specify
the arguments as you normally would: Surround with double quotes if the value contains spaces,
else you can skip the quotes.

One important exception is arguments ending with a backslash, such as a directory path written as
`%SHADOW_DRIVE_1%\Data\`. When ShadowRun surrounds it with double quotes, the trailing backslash
ends up directly in front of the closing quote: `"A:\Data\"`. Most programs, rclone included, split
their command line into arguments according to the standard rules of the Microsoft C/C++ runtime,
where a backslash in front of a double quote means that the double quote is a literal character and
not the end of the argument. The argument then continues into the following arguments. For example,
assuming the shadow copy gets mounted as drive `A:`, the following command:

```console
shadowrun.exe -env -mount -exec=C:\Tools\Rclone\rclone.exe C: -- sync %SHADOW_DRIVE_1%\Data\ remote:Data
```

will execute rclone with the command line:

```text
"C:\Tools\Rclone\rclone.exe" "sync" "A:\Data\" "remote:Data"
```

which rclone reads as only two arguments, `sync` and `A:\Data" remote:Data`, and fails because the
destination is missing.

The simplest solution is to leave out the trailing backslash, `%SHADOW_DRIVE_1%\Data`, which works
just as well with most programs. Where you do need it, for example to refer to the root of the drive,
you can double it: `%SHADOW_DRIVE_1%\\`. Two backslashes in front of a double quote are read as one
backslash followed by the closing quote, so the program receives `A:\`. This only works when the
argument is not also enclosed in double quotes on the ShadowRun command line, since ShadowRun's own
command line parsing would then already reduce the two backslashes to one.

Not all arguments can be quoted though. For example if you were to run the following
command it would fail for same reason as when you try to execute "dir" including the
quotes in a command prompt ('"dir"' is not recognized as an internal or external command)

```console
shadowrun.exe -env -mount -wait -exec=C:\Windows\System32\cmd.exe C: -- /C dir %SHADOW_DRIVE_1%
```

To solve this there is an option `-no-quote`, or `-nq`, which disables the forced quoting.
This means, though, that it is a bit more cumbersome to specify values with space,
which actually needs quoting: You have to surround them with triple quotes! The reason
is that you need one pair of quotes for the value to appear as one entry from your
shell and into the ShadowRun application. But when the application reads the value it
will "consume" the quotes, so when sending the value along to the exec command then it
would not be quoted. Therefore you need an additional pair of quotes for the exec command.
But now you get the problem of quotes inside quotes, so you need some kind of escaping.
Adding an extra quote is the best way to do this, so this means you need triple quoting

```console
-arg="""C:\Program Files"""
```

Note that the `-nq` option applies to all arguments of the executed command, both those
specified with `-arg` and those after `--`, regardless of where among the options you put it.
It is not possible to have the forced quoting for some arguments and not for others: With
`-nq`, every argument that needs quotes must have them added by you, as described above.
Also, specify `-nq` before any `-arg` options: The value of an `-arg` option specified before
`-nq` gets its quotes removed, so even a triple-quoted value would be passed on unquoted.

Added options: `-nq` and `-no-quote`

#### Pass-through exit code

Vshadow returns the following [exit codes](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/shadow.cpp#L28-L34):

- 0 - Success
- 1 - Object not found
- 2 - Runtime Error
- 3 - Memory allocation error

It does check the exit code of the executed command (`-exec`), but if it is nonzero
then vshadow will always just treat it as an error and return its own exit code (value 2).
This means you will not get the exit code of the command back (without parsing the message output),
and if the executed command uses non-zero exit codes for non-error situations this will not
be considered.

ShadowRun will return the exit code from the executed command (`-exec`), so that
you can handle the exit code from shadowrun as you would when running the command directly.
If shadowrun itself fails for some reason, then it will still set its own exit code, so
if there is overlap with the exit codes used by your command you will not be able to tell
from the exit code which of them it came from. To solve this there is a new option,
`-error-code`, which can be set to an integer value which will be used as an offset for
exit code values that shadowrun should return. So if you set `-error-code=1000` then
you will get exit code 1000 instead of 1, 1001 instead of 2 and 1002 instead of 3.
Then you can assume that, if exit code is non-zero then below 1000 it comes from the
executed command, else it comes from ShadowRun.

Note that `-error-code` only applies to errors detected after it has been processed. Errors in
any options specified before it on the command line are reported with the default exit codes,
so you should specify `-error-code` as the first option. An invalid `-log-level` value, or an
unsupported version of Windows, is always reported with the default exit code 2, regardless of
the order of the options.

Added option: `-error-code`

#### Improved wait option

Wait option from the original vshadow is kept in shadowrun, but with different functionality:
Here it waits after the snapshot(s) have been created, and after any exec commands have
been executed, but before starting to clean up. This means you are able to interact with
the temporary shadow copies on the side (similar to the trick I described earlier by
letting vshadow execute Notepad). If you use it to access drive letters mounted with `-mount`,
note that they are not visible to your regular, non-elevated, applications such as Windows
Explorer, so use for example a Command Prompt started with "Run as administrator", see
[automatically mounting](#automatically-mounting).

Added option: `-wait`

### Other changes

#### Backwards compatibility with vshadow syntax

The `-nw` ("no-writer") option from the original vshadow source is implicit, but kept
for compatibility so that you will be able to run shadowrun with the same arguments
as vshadow for the specific functionality that shadowrun has focused on.

#### Improved output

The output messages printed from vshadow are a bit misleading when used for the purpose
described here, since it is not the snapshot creation itself that is our main focus of
attention but the executed command. The snapshot is more or less something that should
just be done silently in the background. For this reason I have done some improvements
to output (logging). First of all a full log level option is introduced (-log-level).
The original vshadow has an option to enable extensive tracing output, but nothing other
than that, and the normal output is pretty verbose. In shadowrun the log level is now
configurable. The default is less verbose than before, and can be set to silent so that
nothing from shadowrun is printed and the only output will be that of the executed command.
Also the messages have been cleaned up a bit, and they are rewritten a bit so that they
do not so much mention "backup" etc.

#### Build configuration

On 64-bit versions of Windows (x64), the VSS framework COM libraries are 64-bit, so the application must
also be. The original vshadow repository contains Visual Studio project, but only with 32-bit (Win32)
build configuration. Attempting to run a 32-bit build will fail mysteriously, but with hints in
Windows Event Log with error messages from VSS regarding COM component not being registered or similar.

### Source code

The source code is still based on the original source code from vshadow. Some smaller
parts of it have been refactored, and of course, some code added for the new features,
and many parts of the original code removed. Though, it is not a complete rewrite.
And I know; it is not a very elegant implementation, definitely not modern C++.
I might consider bigger refactoring, or even reimplementing, in future, but for now
this is a minimal effort project, and the risk of introducing more errors than
I fix is too big. After all, vshadow has been in use for a long time, and if the source
code from the open source repository is more or less the same as is used to build the exe
included in Windows SDK then it has probably been through some tough tests over the years.

I have not been very conscious about compiler version, language version etc.
Using C++ standard features only, avoiding Microsoft specific features, are not considered
important since the VSS integration is Windows specific anyway.

I removed build dependency to C++ ATL (Active Template Library), which is used in the
original (vshadow) source code. It was used solely for the CComPtr smart pointer class,
so I rewrote this to use the Microsoft specific _com_ptr_t class instead, which is very similar.

## Using ShadowRun with Rclone

Picking up on the case of [using VShadow with Rclone](#using-vshadow-with-rclone), where we wanted
to sync a directory `C:\Data\` to the cloud, and by use of rclone one would normally execute

```console
rclone sync C:\Data\ remote:Data
```

Now instead of all the steps and batch scripting needed to make this work with VSS using the
original `vshadow` utility, we can do this very easily with `shadowrun`:

```console
shadowrun.exe -env -mount -exec=C:\Tools\Rclone\rclone.exe C: -- sync %SHADOW_DRIVE_1%\Data remote:Data
```

Note that, compared to the plain rclone command above, there is no trailing backslash after `Data`.
With ShadowRun's default quoting, an argument ending with a backslash is not passed correctly to the
executed command, see [quoting](#quoting) for details.

The examples in this section are written for an interactive Command Prompt. In a batch script you
must write `%%SHADOW_DRIVE_1%%` instead of `%SHADOW_DRIVE_1%`, see
[running ShadowRun from a batch script](#running-shadowrun-from-a-batch-script).

Or, as a bigger example, you can run a sweet little single-liner like this:

```console
shadowrun.exe -env -mount -wait -exec=C:\Tools\Rclone\rclone.exe C: -- sync "%SHADOW_DRIVE_1%\My Files" remote:Files --dry-run --filter-from "%SHADOW_DRIVE_1%\My Files\.rclonefilter" --exclude-if-present .rcloneignore --checkers 6 --transfers 6 --buffer-size 64M --jottacloud-md5-memory-limit 512M --include "/My Files/Pictures/**"
```

No need to author a batch script for `-exec` in advance. No files will be generated, like with `-script`.
Less "moving parts", usually means less risk of unexpected behaviour!

We are using the added features for [setting process environment variables](#setting-process-environment-variables),
[environment variable expansion](#environment-variable-expansion), [automatically mounting](#automatically-mounting)
and [arguments to the executed command](#arguments-to-the-executed-command).
We can also check the exit code, which will be the one from rclone, due to the added
feature [pass-through exit code](#pass-through-exit-code). See also the description of the [quoting feature](#quoting)
for explanation of possible quoting issues.

### Running ShadowRun from a batch script

The examples above are written for an interactive Command Prompt. If you put them in a batch
script (a `.cmd` or `.bat` file), for example to run them as a scheduled task, you must double
the percent signs of the variable references: Write `%%SHADOW_DRIVE_1%%` instead of
`%SHADOW_DRIVE_1%`. This is the same rule as for the variables of a `for` loop.

The reason is that the Command Prompt expands variable references when it reads the line, which
is before ShadowRun has started and set the variables. At an interactive prompt, a reference to
an undefined variable is left as it is, so ShadowRun receives `%SHADOW_DRIVE_1%` and expands it
itself. In a batch script, however, it is replaced with nothing, so ShadowRun receives `\Data`
instead of `%SHADOW_DRIVE_1%\Data`. That is a path on the current drive, most likely `C:\Data`,
which means that rclone syncs the live files instead of the shadow copy, without reporting any
error. If the current drive is a different one, it refers to a folder `Data` at the root of that
drive, if there is one, and `rclone sync` will then make the remote match it, deleting any files
from the remote that are not in it. When the percent signs are doubled, the batch script turns
`%%` into `%`, and ShadowRun receives `%SHADOW_DRIVE_1%\Data` as intended.

As a line in a batch script, the first example above becomes the following. Here option
`-error-code` is also added, as the first option (see [pass-through exit code](#pass-through-exit-code)),
so that exit codes from 1000 and up come from ShadowRun itself, and lower ones from rclone.

```bat
"C:\Tools\ShadowRun\ShadowRun.exe" -error-code=1000 -env -mount -exec=C:\Tools\Rclone\rclone.exe C: -- sync %%SHADOW_DRIVE_1%%\Data remote:Data
```

An alternative, which avoids the doubling, is to put the command in a separate batch script that
ShadowRun executes with option `-exec`. That script runs after ShadowRun has set the variables, so
there the normal single percent signs are correct. For example a script `sync.cmd` containing:

```bat
"C:\Tools\Rclone\rclone.exe" sync "%SHADOW_DRIVE_1%\Data" remote:Data
```

started from the main script with the following command, where `%~dp0` is the directory of the
main script, so that `sync.cmd` is found regardless of the current directory:

```bat
"C:\Tools\ShadowRun\ShadowRun.exe" -env -mount -exec="%~dp0sync.cmd" C:
```

Note also that, even at an interactive prompt, the Command Prompt expands the reference if a
variable with the same name is already defined there, for example after running a script
generated by option `-script`. ShadowRun then receives the old value instead of the reference.
PowerShell does not expand `%...%` references, so there the single percent signs are correct.

If you run the batch script as a scheduled task, remember that ShadowRun needs administrator
privileges, see [requirements](#requirements).

## License

ShadowRun is licensed under the MIT License, see [LICENSE](../LICENSE). It is based on source code
from Microsoft's VShadow sample, which is Copyright (c) Microsoft Corporation and also licensed under
the MIT License.
