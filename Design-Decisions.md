# Design Decisions

On this wiki page we should list out the design decisions that are being taken for the development of vtls and mark them as they are finalized by consensus. If the discussion for any particular item becomes too long, we can migrate it to its own Wiki page.

***

## Type of library
libvtls will be a *shared-object library* that applications can dynamically link to.

## Only client or client and server side API?
This is currently being debated on the [vtls mailing list](https://lists.mayfirst.org/mailman/listinfo/vtls). While it is true that supporting server-side TLS APIs will be extremely difficult, even some rudimentary support might be useful to a variety of application developers. Current consensus *seems* to be at, "it would be a good feature to have in the future, but client-side support only for now"

## Support for more TLS libraries
vtls under libcurl currently supports 11 TLS libraries:
    1 axTLS
    2 DarwinSSL
    3 CyaSSL
    4 GSKit
    5 GnuTLS
    6 NSS
    7 OpenSSL
    8 PolarSSL
I couldn't find the others in the source. Daniel could you please complete this list?
-Darshit

Supporting more libraries will remain the goal of vtls. However, for now vtls will support only the above listed TLS libraries until such a time as there is a stable release of vtls with complete client-side support for the above libraries. Supporting additional TLS libraries should only be done later.


