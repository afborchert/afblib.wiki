# NAME

run\_service -- run a TCP-based service on a given hostport

# SYNOPSIS

    #include <afblib/service.h>

    typedef void (*session_handler)(int fd, void* service_handle);

    void run_service(hostport* hp, session_handler handler,
       void* service_handle);

# DESCRIPTION

_run\_service_ creates a socket with the given address specified by hp
(see [hostport](https://metacpan.org/pod/hostport)), and accepts connections. For each accepted connection,
a process is spawned that invokes the provided _handler_ which is called
with the provided handle _service\_handle_.  As soon the session
handler returns, the spawned off process terminates with an exit code
of 0.

_run\_service_ terminates only in case of errors. _SA\_NOCLDWAIT_
is set for _SIGCHLD_ such that all forked-off processes do not
become zombies.

# AUTHOR

Andreas F. Borchert
