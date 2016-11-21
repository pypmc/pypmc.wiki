Can't remove doc from pypi, workaround is to redirect, following the advice in
http://stackoverflow.com/questions/6521931/how-to-delete-documentation-from-pypi
I upload this `index.html` as a zip file to pypi

```html
<html>
    <head>
        <title>Redirection</title>
        <meta http-equiv="refresh" content="2; URL=https://www.mpp.mpg.de/~beaujean/pypmc/_build/html">
        <meta name="keywords" content="automatic redirection">
    </head>
    <body>
        pypmc's documentation is maintained elsewhere.
        You will be redirected to the new documentation within 2 seconds.
        If the browser does not automatically redirect you, you may want to go to <a href="https://www.mpp.mpg.de/~beaujean/pypmc/_build/html">the destination</a> manually.
    </body>
</html>
```