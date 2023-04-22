# NAME

transmit\_fd -- transmit file descriptors over UNIX domain sockets

# SYNOPSIS

    #include <afblib/transmit_fd.h>

    ssize_t send_fd_and_message(int sfd, int fd, void* buf, size_t buflen);
    ssize_t recv_fd_and_message(int sfd, int* fd_ptr, void* buf, size_t buflen);

    bool send_fd(int sfd, int fd);
    int recv_fd(int sfd);

# DESCRIPTION

File descriptors and the associated access rights can be shared
between processes that are connected through a UNIX domain socket.
If a common ancestor exists, the connection can be created using
_socketpair_:

    int sfds[2];
    if (socketpair(PF_UNIX, SOCK_SEQPACKET, 0, sfds) < 0) {
       // failure
    }

It is advisable to use SOCK\_SEQPACKET here to make sure that
packets consisting of a message and the file descriptor
remain intact. This should have no extra costs in case of
UNIX domain sockets.

File descriptors are always sent along with a message.
In case of _send\_fd\_and\_message_ and _recv\_fd\_and\_message_
the message can be explicitly sent and received. Otherwise,
if no message is needed, _send\_fd_ and _recv\_fd_ provide
a simpler interface. A small message consisting of one byte
is sent nonetheless to distinguish a successful delivery from
the end of input.

All four functions accept the socket file descriptor \_sfd\_
as first parameter. This must be a UNIX domain socket.
_send\_fd\_and\_message_ and _send\_fd_ accept a
file descriptor \_fd\_ as second argument which is sent over
the socket. Each of these function must be matched by
the corresponding function on the receiving side.
While _recv\_fd\_and\_message_ stores the received file
descriptor at the storage pointed to by _fd\_ptr_,
_recv\_fd_ simply returns it.

# DIAGNOSTICS

The return values of _send\_fd\_and\_message_ and
_recv\_fd\_and\_message_ correspond to those of the system
calls _write_ and _read_. -1 is returned in
case of failures.

_send\_fd_ returns a simple Boolean value, indicating
the success. _recv\_fd_ returns the file descriptor
in case of success, and -1 otherwise.

# AUTHOR

Andreas F. Borchert
