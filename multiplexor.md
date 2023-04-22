# NAME

multiplexor -- handle concurrent network sessions

# SYNOPSIS

    #include <afblib/multiplexor.h>

    typedef struct connection {
       int fd;
       void* handle;
       void* mpx_handle;
       // additional private fields
    } connection;

    typedef void (*multiplexor_handler)(connection* link);

    void run_multiplexor(int socket,
       multiplexor_handler open_handler,
       multiplexor_handler input_handler,
       multiplexor_handler close_handler,
       void* mpx_handle);
    bool write_to_link(connection* link, char* buf, size_t len);
    ssize_t read_from_link(connection* link, char* buf, size_t len);
    void close_link(connection* link);

# DESCRIPTION

These functions allow to handle multiple network connections within
one address space by one process without resorting to threads.

_run\_multiplexor_ accepts any number of incoming stream-oriented
network connections coming through _socket_, monitors the existing
connections for incoming data, invokes _ohandler_, if not null, for
each new connection, invokes _ihandler_ whenever the next input packet
can be read using _read\_from\_link_, and allows through
_write\_to\_link_ to file response packets in a non-blocking way. The
close handler _chandler_, if non-null, is invoked by
_run\_multiplexor_ as soon as a session terminates. This function runs
infinitely and returns in case of errors only.

All handlers get a connection handler that allows to distinguish
between individual sessions. Behind _link_ following fields are
provided that might be of interest for the handlers:

- _fd_

    This integer value represents the file descriptor of the network
    connection. It may be used for functions like _getpeername_
    but not for I/O operations like _read_ or _write_.

- _handle_

    This field is initially null and remains untouched by _run\_multiplexor_.
    This handle allows the input handler to recognize new sessions (if the
    handle is null) and to assign a pointer to an object representing the
    associated session.  If this handle is being used and points to a
    dynamically allocated object, it should be disposed by the close handler.

- _mpx\_handle_

    This handle points to an optional handle representing the network
    service that has been passed to _run\_multiplexor_. It can be set to
    null if it is not needed.

Input handlers that want to generate a response packet must use the
_write\_to\_link_ function that works like _write_ but takes a
connection link (passed to the input handler) instead of a file
descriptor. Calls to _write\_to\_link_ never block. The only possible
failure which can be expected from a _write\_to\_link_ invocation is
to run out of memory.

The input handler must not use _read_ but _read\_from\_link_ to
read the next input packet. Multiple calls are not permitted,
i.e. each input handler, if invoked, must call _read\_from\_link_
exactly once. If _read\_from\_link_ gets no more input as the
connection has been closed, the close handler will be invoked,
if defined.

The output buffer that is passed to _write\_to\_link_ is, if
_write\_to\_link_ returns **true**, subsequently owned by this module and
freed when it is no longer needed. It must not be reused or freed by
the caller.

_close\_link_ allows to shutdown the reading side of a connection,
i.e. the input handler will no longer be called, just the pending
list of response packets will be handled.

# AUTHOR

Andreas F. Borchert
