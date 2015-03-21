

# Installation #
The installation procedure needed to get IE6Bar to work is extremely simple. First, you need to make sure that you copy the <em>ie6bar</em> directory from the zip archive to the root of your site.

Second, you need to take care of the dependencies, which are _jQuery_ and the _jQuery Cookie Plugin_.
You can download these yourself, or just copy them from the _js_ folder in the zip archive.
Put the files somewhere in your site root or one of it's subdirectories.
Just remember the path to these files.
If your site already uses these libraries, you can (of course) skip this step.

Third, put the following snippet of HTML in the `<head>...</head>` section of your site.
After doing this, the bar should work already.
Be sure to adjust the paths of the files if you didn't place the _ie6bar_ folder in your website root.

```
<!--[if lte IE 6]>
<script type="text/javascript" src="js/jquery-1.4.2.min.js"></script>
<script type="text/javascript" src="js/jquery.cookie.js"></script>

<link rel="stylesheet" type="text/css" href="ie6bar/css/ie6bar.css" />
<script type="text/javascript" src="ie6bar/js/ie6bar.js"></script>
<![endif]-->
```

## Minified files (recommended) ##
The zip archive contains also minified versions of the javascript and css files.
These files have unnecessary whitespace and comments stripped out, what will reduced the file size.
This way, less bandwidth is needed and the file will be transferred faster.

The minified files are called _`*`.min.css_ and _`*`.min.js_.
So if you want to make use of the minified files, which is recommended, just use the following HTML snippet.

```
<!--[if lte IE 6]>
<script type="text/javascript" src="js/jquery-1.4.2.min.js"></script>
<script type="text/javascript" src="js/jquery.cookie.min.js"></script>

<link rel="stylesheet" type="text/css" href="ie6bar/css/ie6bar.min.css" />
<script type="text/javascript" src="ie6bar/js/ie6bar.min.js"></script>
<![endif]-->
```