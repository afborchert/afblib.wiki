# NAME

concurrency -- retrieve hardware concurrency

# SYNOPSIS

    #include <afblib/concurrency.h>

    unsigned get_hardware_concurrency();

# DESCRIPTION

_get\_hardware\_concurrency_ returns the number of concurrent
threads supported by the current system. This function strives to
return a similar value like _std::thread::hardware\_concurrency()_
in C++. As there is no portable approach to do this, this
function possibly returns 0 if this information is not available.

# AUTHOR

Andreas F. Borchert
