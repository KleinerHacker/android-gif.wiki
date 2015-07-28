# Android GIF Library

The Android GIF Library adds support to decode and show (animated) GIF files on Android OS devices. The architectural structure orientates on the Android `Bitmap` architecture in given Android system. So you can find a class `Gif` that represent the GIF file, a class `GifFactory`to decode a GIF from a source and a class `GifDrawable`to show the GIF with optional animation. Additional you can access a lot of other meta-data of the GIF file and each frame saved in the GIF source like `GifColorTable`, `GifMetadata` or `GifFrame`. Also you can extract each image of a GIF to an own Android `Bitmap`. 

## Decode a GIF source
To decode a source as GIF you must use the `GifFactory. There are a lot of static methods to use for decoding a GIF:
<pre><code>public static Gif decodeByteArray(byte[] bytes, int offset, int length);
public static Gif decodeFile(String pathname);
public static Gif decodeFileDescriptor(Context context, FileDescriptor fileDescriptor);
public static Gif decodeResource(Resources resources, int id);
public static Gif decodeStream(InputStream is);</code></pre>
This functions are exist in `BitmapFactory` too so architecture shows like Android.

## Scale a GIF
There are a method to scale a loaded GIF to a new size like `Bitmap.createScaledBitmap(...)` with this function on `Gif`-Class:
<pre><code>public static Gif createScaledGif(Gif source, int dstWidth, int dstHeight, boolean filter);</code></pre>
This function recalculate the width and height values of global image and each `GifFrame` and scale the contained `Bitmap`s.

## Show animated GIF on Drawable
There a re a new Drawable called `GifDrawable` to show an optional animated GIF. To do this write this code:
<pre><code>final Gif gif = GifFactory.decodeByteArray(buffer, 0, buffer.length);
final GifDrawable myDrawable = new GifDrawable(context.getResources(), gif);
myDrawable.start();</pre></code>
This is a very simple way to show the GIF like a `Bitmap` in Android system with `BitmapDrawable`.

## Other Data
The global data are stored in `Gif` class like loop count or global color table. Each `GifFrame` contains meta-data for each image of a gif like an optional color table, transparency or a delay value. One frame contains additional the single image as `Bitmap` object:
<pre><code>final Bitmap firstImage = gif.getFrames()[0].getImage();</pre></code>
This image can be used to show separately on an own Drawable. 