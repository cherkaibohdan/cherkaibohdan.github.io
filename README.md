# Bohdan Cherkai — personal site (v3)

Rebuild of `~/website-v2`: a dark tech/neuro/finance page that opens on a wide neuron which never stops growing. One static file, no build step, no runtime.

    python3 -m http.server 8732 --directory ~/website-v3

Then open http://localhost:8732/

    index.html   everything: markup, styles, the self-drawing neuron and its endless grow-and-retract loop
    assets/      favicon.png

Tabs below the neuron: About, Projects, Honors, Summer 2027 (each has its own URL, e.g. `/#summer-2027`).
Add `?still` to the URL for a static drawing. Only external request is Google Fonts.
