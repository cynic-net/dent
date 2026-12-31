Dent Usage, Options and Configuration
=====================================

Reading the short [§"Operation Overview"][oper-ov] section in
`doc/operation.md` will make this document considerably easier to
understand.


Arguments
---------

* `dent [options] CONTAINER_NAME [--] [COMMAND [arg ...]]`

Runs the given _COMMAND_ in container _CONTAINER_NAME_ using `docker
exec -it CONTAINER_NAME` or similar. If you supply any _arg_ values
that start with a hyphen, ensure you use the `--` after the container
name to avoid these being parsed as options to Dent.

_CONTAINER_NAME_ is a container name or ID. An existing container with
that name will always be used if present (it will be started if it's
stopped), otherwise it's the name of the container to be created. If
you share the host with other users, you may want to adopt a container
naming convention to avoid name collisions. Dent currently provides
no support for this; it uses the container name exactly as specified.

The default _COMMAND_ is `bash -l` to give an interactive login shell.
Curently _COMMAND_ is always run directly, without a login
environment. To run a single command in your login environment (e.g.,
to use a shell alias) use `-- bash -lc 'cmd arg ...'`.

The user and initial working directory within the container will be
the same as specified by the `docker run` command; this is specified
by the image if Dent created the container. There is currently no
way to override this.

Notes on `docker exec` options:
- The `-t` option (allocate a pseudo-TTY) will be used only if stdin
  is a terminal. There is currently no way to override this.
- The `-i` option (keep stdin open when detached) is always used;
  there seems to be no reason ever not to use it because Dent
  currently does not support `-d` (detached mode).


Options
-------

No container command is run if any of the following options are given. All
except `-h` are errors if used with each other or with a _CONTAINER_NAME_.

* `-h`, `--help`: Ignore all other arguments and print a usage
  summary.
* `-L`, `--list-base-images`: List base images Dent knows it can use
  to create working interactive images.
* `-P FILE`, `--print-file FILE`: Print one of the files used to build
  images: `dockerfile`, `setup-pkg` or `setup-user`. Add `-B` to print the
  version for that base image.
* `--version`: Print the version of Dent.

#### Dent Behaviour

* `-q, --quiet`: Do not print informational lines indicating what Docker
  image and container actions (remove/build/create) are being taken and use
  `docker build --quiet` when building an image.
* `-n, --dry-run`: For commands that would change or execute Docker images
  or containers (including `rmi`, `build`, `run` and `exec`), just print
  the command to stderr. (Unless you use `-q`, the usual user-oriented
  messages about actions to be taken will still appear on stdout.) Build
  configuration is still created, so `--keep-tmpdir` still works. As well
  as testing, this can also be useful to customize image and container
  creation by printing the command that would be executed and then
  executing it by hand with different options.

#### Image Use and Building

If _CONTAINER_NAME_ from "Arguments" above specifies an existing container,
that will be entered. Otherwise Dent must create a container, for which it
needs an image.

The `-i IMAGE`/`--image IMAGE` option (where _IMAGE_ is in `name[:tag]`
format) requests Dent to use an existing image with exactly that name,
downloading it if necessary. (The image is used as-is, without Dent's usual
user setup etc.) Otherwise `-B` must be specified to have Dent create a new
image.

* `-B BASE_IMAGE`, `--base-image BASE_IMAGE`: Build an image from
  _BASE_IMAGE_ and create the container from that. The build is always
  done, but Docker will reuse any layers it has cached from previous
  builds. The image name defaults to `dent/BASE:USERNAME`, with colons
  replaced by periods in _BASE._
* `-t TAG`, `--tag TAG`: Tag for the image built by `-B`. The default is
  the user's login name. It is an error to use this with `-i`.
* `-R`, `--force-rebuild`: Remove any existing image that has the name and
  tag `-B` would use and, ignoring cached layers, rebuild every layer from
  scratch (i.e., use `docker build --no-cache`). This is ignored if `-B` is
  not given, except that it is an error to use it with `-i`.
* `-V`, `--progress`: Show all output from the build. (I.e., use `docker
  build --progress=plain`.)

#### Container Creation

* `-s PATH`, `--share-ro PATH`; `-S PATH`, `--share-rw PATH`: Bind mount
  the directory or file _PATH_ on the host to the same path in the container,
  read-only (`-s`) or read-write (`-S`). Relative paths are relative to
  `$HOME`. These may be given multiple times.

  Prefer sharing a directory to sharing a single file. Many programs,
  including some editors and Git, update a file by writing a new one and
  renaming it over the old. If that's done on the host, the container will
  continue to see the old file; in the container it will usually fail.

  Dent will refuse to create the container if _PATH_ does not exist or you
  do not have permission to see it. (Docker would silently create a missing
  path as an empty directory, usually owned by root.) To bypass this check,
  or to mount at a different path in the container, pass the bind mount
  directly to `docker run`, e.g., `-r=-v=/root/foo:/root/foo:ro`.

* `-r=RUN_OPT`, `--run-opt=RUN_OPT`: Add options to pass to `docker run` at
  container creation. The `=` is required if _RUN_OPT_ starts with a hyphen.
  These are _not_ split the way the shell does, so `-r="-e FOO=bar"` will
  not work; it will pass `-e FOO=bar` as a single argument rather than two
  arguments to `docker run`. Instead, use `-r=-e=FOO=bar`.

  Note also that `-r` can be used _only_ when Dent is creating a new
  container. If it finds an existing container that it would use, it
  will generate an error explaining that the `-r` option would have
  no effect.

#### Container Entry

* `-e NAME`, `--env-copy NAME`: Copy the environment variable _NAME_ from the
  host into the environment of _COMMAND_, if it is set. This may be given
  multiple times, and works on both new and existing containers so long as
  they were created with a [Dent share][oper-share].

#### Development and Debugging

* `--tmpdir TMPDIR`: The directory to use for the Docker build context
  when building an image. Default is a `mkdtmp` name under `/tmp`.
* `--keep-tmpdir`: If a new image is built from a base image, do not
  remove the temporary directory containing the `Dockerfile` and the
  build context. The name of the directory is printed in a message at
  the start of the build. (This message is not suppressed by `-q`.)



<!-------------------------------------------------------------------->
[oper-ov]: ./operation.md#operation-overview
[oper-share]: ./operation.md#dent-share-communications-mechanism
