# NAME

strlist -- dynamically growing list of strings

# SYNOPSIS

    #include <afblib/strlist.h>

    typedef struct strlist {
       char** list;
       size_t len;
       size_t allocated;
    } strlist;

    bool strlist_ready(strlist* list, size_t len);
    bool strlist_readyplus(strlist* list, size_t len);
    void strlist_clear(strlist* list);
    bool strlist_push(strlist* list, char* string);
    bool strlist_push0(strlist* list);
    void strlist_free(strlist* list);

# DESCRIPTION

Objects of type _strlist_ represent lists of character strings.
Any number of strings may be added to such a list. Already added
list members cannot be removed except by clearing the whole list.
This data structure is mainly useful in building up arguments
lists, e.g. for _execvp_.

There is no function that creates or initializes a list. Instead
an initializer is to be used:

    strlist argv = {0};

_strlist_ objects grow by themselves. However, if the number of
elements can be estimated or is known, it might be preferably to
use _strlist\_ready_ to assure that there is space ready allocated
for at least _len_ entries. _strlist\_readyplus_ works similar
to _strlist\_ready_ but adds implicitly the current number of
list members to _len_.

_strlist\_clear_ empties the entire list. _strlist\_push_ adds
the given string to the list. _strlist\_push0_ adds a null-pointer
to the list. This is particularly useful in case of null-pointer-terminated
argument or environment lists.

_strlist\_free_ frees the allocated memory associated with _list_.

# AUTHOR

Andreas F. Borchert
