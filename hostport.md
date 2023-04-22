# NAME

hostport -- support of host/port tuple specifications according to RFC 2396

# SYNOPSIS

    #include <afblib/hostport.h>

    typedef struct hostport {
       // parameters for socket()
       int domain;
       int type;
       int protocol;
       // parameters for bind() or connect()
       struct sockaddr_storage addr;
       socklen_t namelen;
       // next result for get_all_hostports, if any
       struct hostport* next;
    } hostport;

    bool get_hostport(const char* input, int type, in_port_t defaultport,
       hostport* hp);

    bool get_all_hostports(const char* input, int type, in_port_t defaultport,
    hostport* get_all_hostports(const char* input, int type,
       in_port_t defaultport);
    void free_hostport_list(struct hostport* hp);

    bool get_hostport_of_peer(int socket, hostport* hp);

    bool print_sockaddr(outbuf* out, struct sockaddr* addr, socklen_t namelen);
    bool print_hostport(outbuf* out, hostport* hp);

# DESCRIPTION

_get\_hostport_ and _get\_all\_hostports_
support the textual specification of hosts,
either in domain style or as numerical IP address, and an
optional port number. The term hostport was coined within
RFC 2396 which provides the generic syntax for Uniform
Resource Identifiers (URI). This syntax was extended by RFC
2732 to support IPv6 addresses which were already specified
in RFC 2373.

Following syntax is supported:

    hostport        = host [ ":" port ]
    host            = hostname | IPv4address | IPv6reference
    hostname        = { domainlabel "." } toplabel [ "." ]
    domainlabel     = alphanum | alphanum { alphanum  |  "-"  }
                      alphanum
    toplabel        = alpha | alpha { alphanum | "-" } alphanum
    IPv4address     = { digit } "."  { digit } "." { digit } "." { digit }
    IPv6reference   = '[' IPv6address ']'
    IPv6address     = hexpart [ ":" IPv4address ]
    hexpart         = hexseq | hexseq "::" [ hexseq ] | "::" [ hexseq ]
    hexseq          = { hexdigit } | hexseq ":" { hexdigit }

_get\_hostport_ and _get\_all\_hostports_ expect
in _input_ a string that conforms to
the given syntax and returns, in case of success, a _hostport_
structure that can be used for subsequent calls of _socket_ and
_bind_ or _connect_. The socket type can be specified
in _type_, e.g. by chosing _SOCK\_STREAM_ or _SOCK\_DGRAM_.
A zero value is permitted if the socket type remains unspecified.
A default port can be specified using _defaultport_. This port
is taken if no port is specified within _input_.

In addition, a hostport specification is permitted that begins
with '/' or '.'. This is then considered to be the path of a UNIX
domain socket.

A request can possibly deliver more than one result.
_get\_hostport_, if successful, stores the first result into _hp_.
Alternatively, _get\_all\_hostports_ can be used to obtain
all results in the form of linear linked list, chained through
the _next_ member of the _hostport_ data structure. Such a
list can be free'd using _free\_hostport\_list_.

_get\_hostport\_of\_peer_ may be called for connected sockets
and returns, if successful, the peer's address of _fd_
in _\*hp_. _print\_sockaddr_ allows a socket address to be
printed (numerically) to _out_. _print\_hostport_ calls
_print\_sockaddr_ with the socket address stored in _hp_.

# DIAGNOSTICS

All functions returns _true_ in case of success, and
_false_ otherwise.

# AUTHOR

Andreas F. Borchert
