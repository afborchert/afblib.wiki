# NAME

shared\_cv -- POSIX condition variables that are shared among multiple processes

# SYNOPSIS

    #include <afblib/shared_cv.h>

    bool shared_cv_create(shared_cv* cv);
    bool shared_cv_free(shared_cv* cv);

    bool shared_cv_wait(shared_cv* cv, shared_mutex* mutex);
    bool shared_cv_notify_one(shared_cv* cv);
    bool shared_cv_notify_all(shared_cv* cv);

# DESCRIPTION

A shared condition variable is one that can be used in a memory
segment that is shared among multiple processes. By default,
POSIX condition variables must not be shared among multiple processes.
Instead the special attribute _PTHREAD\_PROCESS\_SHARED_ has to
be set to support this setup.

_shared\_cv\_create_ and _shared\_cv\_free_ must be called
by one process only, usually the process that configures the
shared memory segment. The other processes must not invoke
any of the other operations as long as the condition variable
has not been created properly with _shared\_cv\_create_
and the condition variable must no longer be used once it
has been free'd using _shared\_cv\_free_.

The mutex variable that is passed to _shared\_cv\_wait_ must
be likewise a shared one, created by _shared\_mutex\_create_.

_shared\_cv\_notify\_one_ notifies one waiting process, if any,
while _shared\_cv\_notify\_all_ notifies all waiting processes.

# RETURN VALUES

All functions return _true_ in case of success.
In case of failures, _errno_ is set and _false_ returned.

# AUTHOR

Andreas F. Borchert
