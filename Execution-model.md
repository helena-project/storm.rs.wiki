# Ideas about how applications are run on Tock #


## User Space Runnables ##

Different modes that application can be run as.

1. Service - application provides wrapped functionality to other applications.
2. Driver - implements hardware and provides interfaces to read it.
3. Application - uses resources, drivers, services to perform computation.

[Chart of runnables](https://www.lucidchart.com/invitations/accept/2f263872-e879-4d1c-8926-6ab2f132e872)

