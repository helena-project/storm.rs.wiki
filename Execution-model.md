Ideas about how applications are run on Tock


## User Space Runnables ##

Different modes that application can be run as.

1. Service - application provides wrapped functionality to other applications.
2. Driver - implements hardware and provides interfaces to read it.
3. Application - uses resources, drivers, services to perform computation.

![spaces](https://www.lucidchart.com/publicSegments/view/54907f10-0d58-4183-9ddf-793c0a00c874/image.png)

[Chart of runnables](https://www.lucidchart.com/invitations/accept/2f263872-e879-4d1c-8926-6ab2f132e872)

