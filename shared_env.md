# NAME

shared\_env -- pass shared communication domain parameters by environment

# SYNOPSIS

    #include <afblib/shared_env.h>

    struct shared_env {
       char* name;
       unsigned int rank;
    };

    bool shared_env_store(struct shared_env*, const char* prefix);
    bool shared_env_load(struct shared_env*, const char* prefix);

# DESCRIPTION

_shared\_env\_store_ and _shared\_env\_load_ allow to pass the
parameters required for _shared\_connect_ (see [shared\_domain](https://metacpan.org/pod/shared_domain))
through environment parameters.

# AUTHOR

Andreas F. Borchert
