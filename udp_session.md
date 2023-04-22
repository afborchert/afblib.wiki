# NAME

udp\_session -- run an UDP service with sessions

# SYNOPSIS

    #include <afblib/udp_session.h>

    typedef struct udp_connection {
       void* handle;
       void* global_handle;
       // ...
    } udp_connection;

    typedef void (*udp_connection_handler)(udp_connection* link);

    void run_udp_service(hostport* hp,
       int timeout, unsigned int max_retries,
       udp_connection_handler open_handler,
       udp_connection_handler input_handler,
       udp_connection_handler close_handler,
       void* global_handle);

    bool write_to_udp_link(udp_connection* link, void* buf, size_t len);
    ssize_t read_from_udp_link(udp_connection* link, void* buf, size_t len);
    void close_udp_link(udp_connection* link);

# DESCRIPTION

_run\_udp\_service_ creates a socket that listens on the
given hostport and waits for incoming packets. Each packet to
the main socket opens a new session which is responded to
using a new port which is used throughout the session
(as in the TFTP protocol, see RFC 1350).

On each incoming packet to the main socket, _open\_handler_
is invoked which is expected to read one incoming packet
using _read\_from\_udp\_link_. For each incoming packet
for one of the session sockets, _input\_handler_ is
invoked which is likewise expected to invoke
_read\_from\_udp\_link_. Packets may be sent using
_write\_to\_udp\_link_. These packets are retransmitted up to
_max\_retries_ times if no response comes within the
timeperiod of _timeout_ milliseconds. If multiple packets
are sent without responding packets, just the last
packet passed to _write\_to\_udp\_link_ will be retransmitted.

Connections are considered closed
when _close\_udp\_link_ is called, one associated I/O operation
fails, or when the number of retransmissions hits the
maximal number of retries _max\_retries_. Pending output
packets will be sent but no further input accepted.
As soon a connection is no longer in use, _close\_handler_
will be invoked, allowing it to free the resources associated
with that connection link.

A connection link provides following fields:

- _handle_

    This field is initially null and may be freely used to maintain
    a pointer to a custom session object.

- _global\_handle_

    This field depends on the _global\_handle_ parameter passed
    to _run\_udp\_service_.

_run\_udp\_service_ runs normally infinitely and returns in
error cases only.

# AUTHOR

Andreas F. Borchert
