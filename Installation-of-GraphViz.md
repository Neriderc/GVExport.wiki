The module uses [GraphViz](http://www.graphviz.org/) to generate the tree, which is a general purpose graphing tool. If GraphViz is installed on the server the module can use it to generate image files directly. From version 2.1.9, exporting your diagram to SVG, PNG, and JPEG are now supported without needing to have GraphViz installed.

However, you may still want to install GraphViz on the server. This has two advantages. One is that you can generate more file types, and the other is that you can generate on the server instead of the browser. This may be handy when the server is faster, or where you're using a browser that doesn't support the modern browser features needed to generate the output.

Install GraphViz
----------------

If you run a Debian based OS (like Ubuntu), you can install GraphViz by running the command `sudo apt install graphviz`.

If you're using Docker, you could update the Dockerfile apt-install process to include graphviz, or for a once off you could run:

`docker exec -it webtrees apt update && docker exec -it webtrees apt install graphviz`

However, note that while this command installs graphviz in the container, if you rebuild your container it will be lost and you'll have to do it again.

Note that the Cairo backend is required for SVG output. Typically this doesn't require further installation.

Get started
-----------

Now you're set up, see [How to use GVExport](https://github.com/Neriderc/GVExport/wiki/How-to-use-GVExport).