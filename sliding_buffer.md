# NAME

sliding\_buffer -- growing buffer where old contents can be expired

# SYNOPSIS

    #include <afblib/sliding_buffer.h>

    typedef struct {
       size_t offset;
       stralloc sa;
    } sliding_buffer;

    bool sliding_buffer_ready(sliding_buffer* buffer, size_t minspace);
    void sliding_buffer_free(sliding_buffer* buffer);

# DESCRIPTION

A sliding buffer is a _stralloc_-based buffer that dynamically grows
but where just the contents from buffer position _offset_ to _sa.len_
is possibly used and where the buffer contents before _offset_ is no
longer needed. New contents may be added anytime, causing _sa.len_ to
grow. _offset_ may be increased anytime but must not exceed
_sa.len_. This allows to expire no longer needed buffer contents.

_sliding\_buffer\_ready_ makes sure that _minspace_ bytes are available
between _sa.len_ and _sa.a_. To assure this, _sliding\_buffer\_ready_
is free either to grow the buffer (i.e. by resizing _sa.a_ much like
_stralloc\_readyplus_ would do it) or by moving its contents, causing
_offset_ to be set to 0, and _sa.len_ to shrink accordingly. On
success, **true** is returned, in case of failures, i.e. out of memory,
**false** is returned.

_sliding\_buffer\_free_ is a shorthand for _stralloc\_free_ on
_sa_.

# AUTHOR

Andreas F. Borchert
