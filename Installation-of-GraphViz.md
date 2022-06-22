The ouptut format of the module is known as DOT and is used by [GraphViz](http://www.graphviz.org/) which is a general pupose graphing tool. If GraphViz is installed on the server the module can use it to generate image files directly, otherwise, only DOT files can be generated, although the browser output will still work.

If you don't have access to install software on your server, see [this post](https://www.webtrees.net/index.php/en/forum/4-customising/35801-display-complex-all-in-on-tree-with-gvexport?start=20#93222) that describes using the DOT file along with some Windows software.

Install GraphViz
----------------

If you run a Debian based OS (like Ubuntu), you can install GraphViz by running the command `sudo apt install graphviz`.

If you're using Docker, you could update the Dockerfile apt-install process to include graphviz, or for a once off you could run:

`docker exec -it webtrees apt update && docker exec -it webtrees apt install graphviz`

However, note that while this command installs graphviz in the container, if you rebuild your container it will be lost and you'll have to do it again.

Note that the Cairo backend is required for SVG output. Typically this doesn't require further installation.