# NAME

shared\_domain -- communication domain based on shared memory

# SYNOPSIS

    #include <afblib/shared_domain.h>

    struct shared_domain* sd_setup(size_t nbytes,
       unsigned int nofprocesses);
    struct shared_domain* sd_setup_with_extra_space(size_t bufsize,
          unsigned int nofprocesses, size_t extra_space_size,
          const sigset_t* sigmask);
    struct shared_domain* sd_connect(char* name, unsigned int rank);
    void sd_free(struct shared_domain* sd);

    unsigned int sd_get_rank(struct shared_domain* sd);
    unsigned int sd_get_nofprocesses(struct shared_domain* sd);
    char* sd_get_name(struct shared_domain* sd);
    size_t sd_get_extra_space_size(struct shared_domain* sd);
    void* sd_get_extra_space(struct shared_domain* sd);

    bool sd_barrier(struct shared_domain* sd);
    bool sd_write(struct shared_domain* sd, unsigned int recipient,
       const void* buf, size_t nbytes);
    bool sd_read(struct shared_domain* sd, void* buf, size_t nbytes);

    bool sd_shutdown(struct shared_domain* sd);
    bool sd_terminating(struct shared_domain* sd);

# DESCRIPTION

A shared communication domain allows _nofprocesses_ processes
to communicate and synchronize with each other using a shared memory
segment.

A shared communication domain for _nofprocesses_ processes is created
by _sd\_setup_. The internal per-process buffers have a size of
_nbytes_ each. Each shared communication domain is accessible to other
processes belonging to the same user through a temporary file in `/tmp`
whose name can be retrieved using _sd\_get\_name_. A shared communication
domain can be released using _sd\_free_. While _sd\_setup_ must be
called by one process only, _sd\_free_ is to be called by all
participating processes when access is no longer required.

_sd\_setup\_with\_extra\_space_ works like _sd\_setup_ but
allocates a shared memory segment with extra space of
_extra\_space\_size_ bytes. This extra space can be accessed
through _sd\_get\_extra\_space_ and its size can be retrieved
using _sd\_get\_extra\_space\_size_. If _sigmask_ is non-null,
all included signals will be blocked whenever mutexes
of the shared domain are locked.

Other processes are free to connect to an already existing
shared communication domain using _sd\_connect_ where the _name_
and the rank (in the range of 0 to _nofprocesses_-1) are to
be specified.

Communication among the processes of a shared communication domain
is possible through _sd\_write_ and _sd\_read_. Both functions block
until the full amount has been written or read. Both operations
work atomically even if the number of bytes exceeds that of the
internal buffer size. This means that multiple write operations
to the same process will never mix nor do concurrent read operations
by one process (possible through multiple threads) interfere with
each other.

_sd\_barrier_ provides a simple synchronization mechanism among
all processes of a shared communication domain. Each process
who calls _sd\_barrier_ is suspended until all processes
have invoked _sd\_barrier_. Barriers should no longer be
used as soon as one or more processes of the shared
communication domain terminated. It is the responsibility
of the process that created the shared communication domain
to invoke _sd\_shutdown_ as soon as one of the participating
processes terminates. _sd\_barrier_ returns _false_ if
_sd\_shutdown_ has already been invoked or if the associated
shared mutex is found to be in an inconsistent state due to
the termination of the holding process.

The process which invoked _sd\_setup_ is free to call
_sd\_shutdown_. This will wake up all processes waiting
in _sd\_barrier_, _sd\_write_, or _sd\_read_ and causing
them to fail. _sd\_terminating_ can be used by all
processes to check if _sd\_shutdown_ has been called before.

# AUTHOR

Andreas F. Borchert
