After you download the repository `.zip` file, unzip it in a new folder. Place your glyph SVG's in the `./glyphs/` folder, and double-click `run.bat`. You should see that the script generated a Truetype font file called `output.ttf` which you can then install and use.

Now, the name of these SVG files matter; you have to name them according to their Unicode hexadecimal value.

For instance, the SVG file containing the lower-case a should be named `0x0061.svg`.

If you need help with this naming convention, try doing the following : 
* Go to [https://r12a.github.io/app-conversion/](https://r12a.github.io/app-conversion/)
* Put the character you want (for instance, the lower-case a) into the green box at the top of the web page
* Copy the number in the "Hexadecimal" box (for instance, 0061)
* Add "0x" to the beginning and ".svg" to the end (for instance, 0x0061.svg)

That is what your SVG file should be named.