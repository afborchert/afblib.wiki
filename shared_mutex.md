# NAME

shared\_mutex -- POSIX mutex variable that is shared among multiple processes

# SYNOPSIS

    #include <afblib/shared_mutex.h>

    bool shared_mutex_create(shared_mutex* mutex);
    bool shared_mutex_create_with_sigmask(shared_mutex* sm,
       const sigset_t* sigmask);
    bool shared_mutex_free(shared_mutex* mutex);

    bool shared_mutex_lock(shared_mutex* mutex);
    bool shared_mutex_unlock(shared_mutex* mutex);

    bool shared_mutex_consistent(shared_mutex* mutex);

# DESCRIPTION

A shared mutex variable is one that can be used in a memory
segment that is shared among multiple processes at possibly
different addresses in their respective address spaces. By default,
POSIX mutex variables must not be shared among multiple processes.
Instead the special attribute _PTHREAD\_PROCESS\_SHARED_ has to
be set to support this setup. In addition, _PTHREAD\_MUTEX\_ROBUST_,
if supported by the local platform, is enabled to make sure that
a mutex lock is released when its holder terminates (see below).

_shared\_mutex\_create_ and _shared\_mutex\_free_ must be called
by one process only, usually the process that configures the
shared memory segment. The other processes must not invoke
any of the other operations as long as the mutex variable
has not been created properly with _shared\_mutex\_create_
and the mutex variable must no longer be used once it
has been free'd using _shared\_mutex\_free_.

_shared\_mutex\_create\_with\_sigmask_ can be used instead
of _shared\_mutex\_create_. The signals included in _sigmask_,
if non-null, will then be blocked whenever the mutex is locked.
This is useful as a safeguard against signals like _SIGTERM_
which would otherwise terminate the process while holding a mutex.

Mutexes created by _shared\_mutex\_create_ are robust.
Processes that terminate while having a shared mutex
in a locked state, leaving it in a state which is considered
inconsistent. The next _shared\_mutex\_lock_ operation that
succeeds in acquiring the lock will return false and
set _errno_ to _EOWNERDEAD_. In this case, a consistency
check should take place and _shared\_mutex\_consistent_
invoked for the mutex:

    if (!shared_mutex_lock(&mutex)) {
       if (errno != EOWNERDEAD) {
          return false; // some other error
       }
       // we got the lock but have to check for inconsistencies
       shared_mutex_consistent(&mutex);
    }
    // critical region
    shared_mutex_unlock(&mutex);

Note that not all platforms support robust mutexes.

_shared\_mutex\_free_ must not be called while the mutex
is possibly locked.

# RETURN VALUES

All functions return _true_ in case of success.
In case of failures, _errno_ is set and _false_ returned.

# AUTHOR

Andreas F. Borchert
