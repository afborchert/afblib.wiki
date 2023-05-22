# NAME

pconnect -- create a pipeline to a given command

# SYNOPSIS

    #include <afblib/pconnect.h>

    enum {PIPE_READ = 0, PIPE_WRITE = 1};

    typedef struct pipe_end {
       int fd;
       pid_t pid;
       int wstat;
    } pipe_end;

    bool pconnect(const char* path, char* const* argv,
          int mode, pipe_end* pipe_con);
    bool pconnect2(const char* path, char* const* argv,
          int mode, int fd, pipe_end* pipe_con);
    bool phangup(pipe_end* pipe_con);
    bool pshare(pipe_end* pipe_con);
    bool pcut(pipe_end* pipe_con);
    bool pwait(pipe_end* pipe_con);

# DESCRIPTION

_pconnect_ provides a safe alternative to _popen_ by avoiding
the invocation of a shell to interpret a command line. Instead of
a command string, a path for the command and an argument list is
passed to _pconnect_ that are passed directly to [execvp(2)](http://man.he.net/man2/execvp)
in the forked-off process. The _mode_ which has to be either
_PIPE\_READ_ or _PIPE\_WRITE_ selects the end of the pipe that
is left to the invoking process. Pipelines created by _pconnect_
are to be closed by _phangup_ which waits for the forked-off
process to terminate and returns its status in the _wstat_ field.

_pconnect2_ works similar to _pconnect_ but connects in the spawned off
process _fd_ to the remaining standard input or output file descriptor
not connected to the pipeline. This allows pipelines to be chained.
However, _fd_ needs to be shared using _pshare_ (see below) if
this file descriptor belongs to another pipe end returned by
_pconnect_ or _pconnect2_.

All pipe ends returned by _pconnect_ and _pconnect2_ are protected
against being inherited through _fork_ or _exec_. This protection
can be lifted using _pshare_. This is necessary if a pipe end
is to be inherited to forked-off process. In case of a shared pipe end,
_pcut_ and _pwait_ can be used instead of _phangup_. _pcut_
closes the file descriptor associated with the pipe end while
_pwait_ waits for the associated process to terminate.
This separation allows _pcut_ to be invoked immediately after
the invocation of _fork_ on the parent side.

# DIAGNOSTICS

All functions return true on success and false otherwise.

# EXAMPLE

The following example retrieves the output of \`\`ps -fu login''
where `login` is some given login name:

    char ps_path[] = "/usr/bin/ps";
    strlist argv = {0};
    strlist_push(&argv, ps_path);
    strlist_push(&argv, "-fu");
    strlist_push(&argv, login);
    strlist_push0(&argv);
    pipe_end pipe;
    bool ok = pconnect(ps_path, argv.list, PIPE_READ, &pipe);
    strlist_free(&argv);
    if (!ok) return 0;

    stralloc ps_output = {0};
    ssize_t nbytes;
    char buf[512];
    while ((nbytes = read(pipe.fd, buf, sizeof buf)) > 0) {
       stralloc_catb(&ps_output, buf, nbytes);
    }
    phangup(&pipe);

# AUTHOR

Andreas F. Borchert
