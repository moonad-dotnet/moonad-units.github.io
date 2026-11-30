# moonad-units.github.io

The site of [Moonad.Units](https://github.com/moonad-dotnet/moonad.units), F#'s units of measure for C#, published at https://units.moonad.net.

It's a single static page, `index.html`, with no build step:

- the guide chapters are Markdown, in the `<script type="text/plain" id="d:...">` blocks, rendered in the browser;
- the bench on the home page runs `Engine`, the rules of the generator and the analyzer for the 38 built-in units, checked against the compiler for every pair of units;
- `thumbnail.png` is the 1200×630 image for link previews, and `favicon.ico` is the Moonad mark.
