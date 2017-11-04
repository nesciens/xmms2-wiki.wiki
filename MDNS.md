mDNS is also known as [zeroconf](https://en.wikipedia.org/wiki/Zeroconf), [bonjour](http://developer.apple.com/networking/bonjour/) and so on. This makes XMMS2 announce it's availablity via the mDNS protocol. Currently there are two different implementations in XMMS2. One for the [avahi](http://www.avahi.org) library and the other for MacOSX's DNS\_SD library. Waf will build the one that you have installed.

Clients should implement mDNS lookup by looking up \_xmms2.\_tcp service. An example is in the [[Client:Promoe]] or [[Client:Esperanza]] ServerBrowser.
