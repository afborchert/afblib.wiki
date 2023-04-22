# NAME

tokenizer -- split a 0-terminated stralloc object into a list of strings

# SYNOPSIS

    #include <afblib/tokenizer.h>

    bool tokenizer(stralloc* input, strlist* tokens);

# DESCRIPTION

The function _tokenizer_ accepts a nullbyte-terminated stralloc object
and splits it into whitespace-separated tokens. All characters for
which `isspace` (see the [ctype](https://metacpan.org/pod/ctype) manpage) returns true are treated
as whitespace. Sequences of whitespaces are considered as one field
separator. All whitespaces within _input_ are replaced by nullbytes.

_tokens_ is initially emptied, and then subsequently filled
with all tokens found. Each of the tokens consists of at least
one non-whitespace character. Hence, the list of tokens will
be empty if _input_ is empty (beside the terminating nullbyte)
or is filled with whitespaces only.

# DIAGNOSTICS

In case of failures, _tokenizer_ returns false. Otherwise the return
value is true.

# AUTHOR

Andreas F. Borchert
