== C header inclusion ==
To avoid loop in inclusion of C header, when you want to include a header, define NAME_H and check before if it has not been already define. e.g. to include foo.h : 


    #ifndef FOO_H
    #include "foo.h"
    #define FOO_H
    #endif
    
