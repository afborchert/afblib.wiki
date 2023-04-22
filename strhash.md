# NAME

strhash -- hash tables for pairs of strings

# SYNOPSIS

    #include <afblib/strhash.h>

    typedef struct strhash_entry {
       char* key;
       char* value;
       struct strhash_entry* next;
    } strhash_entry;

    typedef struct strhash {
       unsigned int size, length;
       strhash_entry** bucket;
       unsigned int it_index;
       strhash_entry* it_entry;
    } strhash;

    int strhash_alloc(strhash* hash, unsigned int size);
    int strhash_add(strhash* hash, char* key, char* value);
    int strhash_remove(strhash* hash, char* key);
    unsigned int strhash_length(strhash* hash);
    int strhash_exists(strhash* hash, char* key);
    int strhash_lookup(strhash* hash, char* key, char** value);
    int strhash_start(strhash* hash);
    int strhash_next(strhash* hash, char** key);
    int strhash_free(strhash* hash);

# DESCRIPTION

Objects of type _strhash_ represent tables of string-valued
key/value-pairs. Individual entries can be looked up by key.
Multiple entries with an identical key are not permitted.

Each _strhash_ object must be initialized first by invoking
_strhash\_alloc_ and by specifying the size of the bucket table
which depends on the expected number of to be stored pairs.
Tables can accomodate any number of entries independent from
this size but the performance degrades if the bucket table
is too small.

Entries can be added by _strhash\_add_. Entries with duplicate
keys are, however, not accepted. Existing entries can be
removed by _strhash\_remove_. The number of entries within
the hash table is returned by _strhash\_length_.
_strhash\_exists_ allows to test whether a pair with the
given key exists within the table. _strhash\_lookup_ returns
the pair with the given key, if existent.

_strhash\_start_ and _strhash\_next_ allow to iterate through
all entries of a hash table.

_strhash\_free_ allows to free any memory associated with
_hash_.

# DIAGNOSTICS

All functions with the exception of _strhash\_exists_
return 1 in case of success and 0 otherwise.

# AUTHOR

Andreas F. Borchert

(The hash function has been taken from Dan J. Bernstein.)
