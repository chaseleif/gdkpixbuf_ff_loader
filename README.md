## gdk-pixbuf farbfeld loader

#### **NOTE**
See [suckless](https://tools.suckless.org/farbfeld/) site for more information.

Farbfeld images have an alpha channel,
if you save an image without alpha then the alpha is just set to 255.

The gdk-pixbuf **uses only 8-bits per channel** whereas farbfeld **uses 16**.

Rendered images are **8-bits** per channel (the 16 bits are scaled to 8).

When saving images, the 8-bits are expanded into 16.

This is a limitation of gdk-pixbuf and isn't necessarily a problem,
just something to keep in mind.

One purpose of the module's begin\_load, load\_increment, stop\_load
is to partially render an image before all of the bytes have been seen.

I don't do this.
- In begin\_load, I initialize the "stream"
- In load\_increment, I append bytes
- In stop\_load, I render the image as it is in a pixbuf
  - afterwards, if the requested dimensions are different, I scale the image.

It is much simpler to handle all of the bytes as a complete image.
___
### Usage

After installation, any program that uses gdk-pixbuf will be able to
load images, save images, render thumbnails, etc.,  for ff images automagically.
___
### Easy installation

There is a patch available for [gentoo](https://github.com/chaseleif/gentoo)
in `patches/x11-libs/gdk-pixbuf-2.44.8`.

1) Just put that patch in `/etc/portage/patches/x11-libs/gdk-pixbuf-2.44.8/`
2) Then `emerge --oneshot x11-libs/gdk-pixbuf`

If you're using gentoo then this is easier,
if you're not then maybe you should be.
___
### Building

1) Get required dependency CFLAGS and LDFLAGS from `pkg-config`
  - `pkg-config --cflags --libs gdk-pixbuf-2.0 gio-2.0`
2) Compile to make the dynamic library
  - cflags needs to have `-fPIC -shared` for the dynamic library
  - `$(CC) $(CFLAGS) io-ff.c -o libpixbufloader-ff.so $(LDFLAGS)`
___
### Manual installation

*(actions to be done in `su`)*
- Move the library to be with the other loaders
  - the path may be `/usr/lib64/gdk-pixbuf-2.0/2.10.0/loaders/`
  - to search: `find / -type f -name libpixbufloader-*.so 2>/dev/null`
- Rebuild the pixloader cache
  - `gdk-pixbuf-query-loaders --rebuild-cache`
