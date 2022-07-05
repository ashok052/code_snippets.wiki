* [Basic template](https://github.com/ashok052/code_snippets/wiki/_new#basic-template)
* [Temporary files](https://github.com/ashok052/code_snippets/wiki/_new#temporary-files)
* [Command substitution](https://github.com/ashok052/code_snippets/wiki/_new#command-substitution)
* [Redirection and system files](https://github.com/ashok052/code_snippets/wiki/_new#redirection-and-system-files)
* [Other tips](https://github.com/ashok052/code_snippets/wiki/_new#other-tips)
* [References](https://github.com/ashok052/code_snippets/wiki/_new#references)

It is common in a lot of environments to see bash scripts that have no error checking or parameter validation and just fumble along doing random stuff if called incorrectly or if operations fail. We need to not do any of that. Instead, we need to treat these like real programs and expect them to be of decent quality.

The guidelines here are intended to make these scripts reliable and safe for people to call. The template below contains a lot of standard stuff and is intended to be easy to copy and modify.

See Google's document for some good background information as well: https://google.github.io/styleguide/shellguide.html

# Basic Template
By default, bash is very permissive, and this can lead to a script fumbling through a bunch of actions even after things have gone horribly wrong. This can be avoided to a large extent by turning on the `errexit` and `nounset` options. Some folks on the internet will tell you that it's impure to use `errexit` and `nounset` in this way and that you should wrap every single command with error trapping instead. They are wrong, for at least two major reasons:

1. In the vast majority of circumstances, the correct thing to do when a called process fails is to stop and report the error. Using `errexit` accomplishes this while still allowing the code to be readable. For the few cases where you do want to continue, you can trap the error and do that.
2. Running through a bunch of later commands that assume prior things worked and might not even have all the variables in their arguments set after an earlier failure is just plain dangerous. Doing that has the potential to cause a problem much worse than the script failing to complete.

To handle a case where you want to trap an error instead of exiting the script, a construction like this will do it:
```
rc=0
some_command_that_might_fail || rc=$?
# now you can switch on the value of rc
```
These scripts should usually use [getops](http://wiki.bash-hackers.org/howto/getopts_tutorial) to handle command line arguments, and all scripts should provide help. As an alternative to getops, the procedure described at http://wiki.bash-hackers.org/scripting/posparams can also be used, which allows GNU-style long options but requires a bit more care when dealing with the arguments that that take arguments. Whichever style you use, keep the options in alphabetical order so it is easy to edit them.

Note: Once we drop Mac support, we can use the Linux-enhanced "getopt", which supports the GNU-style long options with less manual work than the template below.

Please read and understand the comments in these examples (in particular the ones that check the number of arguments), and if you change your script in such a way that they become untrue then either edit or delete them as required. Incorrect or outdated comments are worse than no comments.

The template below may be useful (first the getopts version, then the alternate version):
```
  #!/bin/bash
  
  set -o errexit
  set -o nounset
  
  usage() {
    [[ $# -gt 0 ]] && echo "$1" >&2 && echo >&2
    cat >&2 << EOF
  Run a sample program as a demonstration.
  
  Usage: $(basename "$0") [options] f1 f2
  supported options:
    -a val  set the value of the a parameter
    -b val  set the value of the b parameter (default 0)
    -c      set the c flag
    -h      display this help
  
  Notes:
  This is where details go. This section may be omitted if not needed.
  
  Examples:
  my_script -c xxx yyy
  
EOF
  
  [[ $# -gt 0 ]] && exit 1 || exit 0
  }
  
  # Use this short circuit if the script has any required arguments
  [[ $# -gt 0 ]] || usage "Missing required args"
  
  # define default u front
  # note that it is easier to check for an empty parameter than a nonexistent one
  val_a=
  val_b=0
  c_flag=0
  
  # process arguments
  while getops ":a:b:ch" opt; do
    case $opt in
      a)  val_a=$OPTARG;;
      b)  val_b=$OPTARG;;
      c)  c_flag=1;;
      h)  usage;;
      \?)  usage "Invalid option: -$OPTARG";;
      :)  usage "Option -$OPTARG requires an argument";;
    esac
  done
  shift $(($OPTIND - 1))
  
  # check for the correct number of positional parameters and show help if needed
  [[ $# -eq 2 ]] || usage "Expected 2 positional args"
  
  # save all arguments  into local variables
  # if we change the parameter order or which parameters are optional, then the work done below this section is still correct
  f1=$1
  f2=$2
  
  # use the local variables to perform work
  echo "f1 = $f1"
  echo "f2 = $f2"
  echo "val_a = $val_a"
```

```
  #!/bin/bash
  
  set -o errexit
  set -o nounset
  
  usage() {
    [[ $# -gt 0 ]] && echo "$1" >&2 && echo >&2
    cat >&2 << EOF
  Run a sample program as a demonstration.
  
  Usage: $(basename "$0") [options] f1 f2
  supported options:
    -a val  set the value of the a parameter
    -b val  set the value of the b parameter (default 0)
    -c      set the c flag
    -h      display this help
  
  Notes:
  This is where details go. This section may be omitted if not needed.
  
  Examples:
  my_script -c xxx yyy
  
EOF
  
  [[ $# -gt 0 ]] && exit 1 || exit 0
  }
  
  # Use this short circuit if the script has any required arguments
  [[ $# -gt 0 ]] || usage "Missing required args"
  
  # define default u front
  # note that it is easier to check for an empty parameter than a nonexistent one
  val_a=
  val_b=0
  c_flag=0
  
  # process arguments
  while [[ $# -gt 0 ]]; do
    case "$1" in
      -a)
          val_a=$2
          shift 2;
      -b)
          val_b=$2
          shift 2;;
      -c)
          c_flag=1
          shift;;
      -h | --help)
          usage;;
      --) shift; break;; # End of all options
      -*) usage "Error: Unknown option: $1";;
      *)  break;; # No more options
    esac
done
  
  # check for the correct number of positional parameters and show help if needed
  [[ $# -eq 2 ]] || usage "Expected 2 positional args"
  
  # save all arguments  into local variables
  # if we change the parameter order or whihc parameters are optional, then the work done below this section is still correct
  f1=$1
  f2=$2
  
  # use the local variables to perform work
  echo "f1 = $f1"
  echo "f2 = $f2"
  echo "val_a = $val_a"
```
# Temporary files
We should always use a unique directory for temporary files and clean it up when we are finished. This will vary a bit depending on circumstances but this version is pretty common. This should be done in the "work" section of the script as opposed to before the arguments are checked. Generally, we want to only do work if needed, and sometimes it matters, for instance, if the disk is full we can still print the usage as long as we don't fail an operation first.
```
tmpdir=$(mktemp -d)
cleanup() {
  rm -rf "${tmpdir}"
}
trap cleanup EXIT

# now put files in ${tmpdir}
```
# Command Substitution
Command substitution is a powerful feature, but it is best to avoid directly using it on commands that might fail in the middle of another command.
```
# this will always detect any errors and stop the script
cmd_result=$(get_data_from ${unreliable_sources})
parse_and_propogate_data "${cmd_result}"

# this one can silenty pass garbage (e.g partial input) to the downstream program
parse_and_propogate_date "$(get_data_from ${unreliable_sources})"
```
# Redirection and system files
In general, if you are writing a script that you expect people to run under sudo, you might be tempted to redirect some output to system files. Don't.

People tend to troubleshoot problems with those scripts by trying to run individual commands with sudo, and this practice causes them to have to make significant changes for them for that to work.
```
# this will fail if you naively try to run it with sudo
echo "%wheel ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/80-wheel-users

# this will work if you run each line with sudo
echo "%wheel ALL=(ALL) NOPASSWD: ALL" > 80-wheel-users
cp 80-wheel-users /etc/sudoers.d/80-wheel-users

# this is how you would have to run the first command above with sudo,
# and the quoting would get worse with a more complicated construction
sudo bash -c 'echo "%wheel ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/80-wheel-users'
```

# Testing flag arguments
It is common practice to use 0 and 1 for flags, but if you've ever debbgged your script using `set -x` you will get unhelpful output like this at those checks.
```
+ [[ 1 == 1 ]]
```
or
```
+ [[ 0 == 1 ]]
```
As an alternative, considering spelling them out like this:
```
dry_run=no_dry_run
...
    n) dry_run=dry_run;;
...
if [[ ${dry_run} == dry_run ]]; then
...
```
Now when debugging, the output will look like this instead:
```
 + [[ dry_run == dry_run ]]
```
or
```
+ [[ no_dry_run == dry_run ]]
```
This can make an even bigger difference when the same script tests several different flags, since you'll be able to tell them apart in the debug output.

# Other tips
Generally, all variables should be quoted unless you know it's safe or are purposefully intending to break it up on words. Note that `${var}` and `"$var"` are not the same but `"${var}"` and `"$var"` are. The braces used in this way only affect when variables appear in the same word as other text,`"${var}ext"`

Define a `log` function and use it instead of `echo`. Log output should go to `stderr`, not `stdout` and this function makes that easy. You don't have to include the timestamp, but in most cases it's useful. This practice makes it easy to avoid polluting your output with logging messages. Not all scripts have output, but being in the habit of always using `stderr` for logs makes it easy to work with the ones that do.
```
log() {
    local prefix="$(date +%Y-%m-%dT%H:%M:%S) $1 -"
    shift
    echo "${prefix}" "$@" >&2
}
log INFO "This is a test"
```

# References
Reference for basic tips http://wiki.bash-hackers.org/scripting/style

Reference for test conditions: http://wiki.bash-hackers.org/commands/classictest

Reference for parameter expansion: http://wiki.bash-hackers.org/syntax/pe

Alternative reference for parameter expansion: https://www.tldp.org/LDP/abs/html/parameter-substituion.html

Reference for internal variables: http://tldp.org/LDP/html/internalvairbales.html
