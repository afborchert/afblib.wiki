# Manual pages of afblib

## Utilities

 * [[concurrency]] – how many threads are supported by the hardware?
 * [[sliding_buffer]] – stralloc-based data structure
 * [[strhash]] – simple hash table for strings
 * [[strlist]] – simple lists of strings
 * [[tokenizer]] – splitting a stralloc object in words

## Buffered input and output

_inbuf_ and _outbuf_ provide a very simple alternative to _stdio_:

 * [[inbuf]] – buffered input stream
 * [[inbuf_readline]] – reading an input line from a buffered input stream
 * [[inbuf_sareadline]] – reading an input line into a stralloc object from a buffered input stream
 * [[inbuf_scan]] – reading controlled by a regular expression from a buffered input stream
 * [[outbuf]] – buffered output stream
 * [[outbuf_printf]] – printf for a buffered output stream

## Safer alternatives for invoking programs

 * [[pconnect]] – safe alternative to popen()
 * [[ssystem]] – safe alternative to system()

## Socket utilities

 * [[hostport]] – support of hostport specifications according to RFC 2396
 * [[transmit_fd]] – pass file descriptors across a unix domain socket

## Parallel sessions for network services

 * [[service]] – network service with one process per session
 * [[preforked_service]] – network service with preforked processes
 * [[multiplexor]] – low-level event loop for single-thread network services`
 * [[mpx_session]] – network service with parallel sessions based on an event loop
 * [[mt_service]] – network service with parallel sessions based on threads
 * [[udp_session]] – sessions on base of udp sockets (similar to TFTP protocol)

## Communication domains for multiple processes based on shared memory

 * [[shared_cv]] – condition variable that can be used by multiple processes on shared memory
 * [[shared_domain]] – shared memory based communication domain for a fixed number of processes
 * [[shared_env]] – environment parameters for communication domains
 * [[shared_mutex]] – mutex variable that can be used by multiple processes on shared memory
 * [[shared_rts]] – runtime environment for processes with a shared communication domain
