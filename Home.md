#Implementation of web performance techniques

* Minify files (js, css, html) -> removes comments, spaces, and others to reduce the file size. (Be careful when remove spaces from html file. It may affect the final result, e.g., in `<pre>` tag). This is used in deploy enviroment.

* Turn on GZIP in your WebServer in order to compress your files before to send to the user's browser. Some servers, by default, compress just HTML files. So you will probably need to configure the other file types.