Let's have a rough plan for what we want to generate/output

```ahex
# Comments are ignored and are not present in the output

# Lines consisting of hex octets are input data. They will be reflowed automatically
00 11 22 33 44 55 66 77 88

# Lines with offsets can be used to create discontinuities
# If omitted, data is assumed to continue the previous offset, which starts at 0 unless overridden
# Missing bytes will still take up space (unless entire rows are missing, which are replaced with ...)
0010 A0 A1 A2 A3 A4
0020 B0 B1 B2 B3 B4 B5 B6
0060 FF FF FF FF

# Layout can be controlled with \width BYTES_PER_ROW. It takes effect from this point onwards. Defaults to 16
\width 16

# Capitalisation will be normalised to ALLCAPS. You can control this with \lower and \upper
# These take effect this this point onwrads
\lower
\upper

# Missing bytes are by default replaced with spaces
# You can change this with \missing ?
\missing ?
\missing .

# You can highlight regions of bytes with inclusive ranges
# You can either use 16 pre-defined highlight styles, or some basic pseudo CSS
\highlight [0000:0019]      \1
\highlight [0020,0021,0022] \2
\highlight [0024:0026,0028] fill:green;stroke:green;stroke-width:1;fill-opacity:0.3;stroke-opacity:0.9
```

```html
<pre style="position: relative"><svg style="position: absolute; z-index:10" width="100%" height="100%" top="0" left="0" xmlns="http://www.w3.oprg/2000/svg">
  <rect width="400" height="39" x="38" y="0" style="fill:red;stroke:red;stroke-width:1;fill-opacity:0.3;stroke-opacity:0.9"/>
  <rect width="68" height="19" x="38" y="40" style="fill:blue;stroke:black;stroke-width:1;fill-opacity:0.3;stroke-opacity:0.5"/>
  <rect width="68" height="19" x="132" y="40" style="fill:green;stroke:green;stroke-width:1;fill-opacity:0.3;stroke-opacity:0.9"/>
  <rect width="25" height="19" x="225" y="40" style="fill:green;stroke:green;stroke-width:1;fill-opacity:0.3;stroke-opacity:0.9"/>
</svg><code>0000 <span>00</span> <span>11</span> <span>22</span> <span>33</span> <span>44</span> <span>55</span> <span>66</span> <span>77</span> <span>  </span> <span>  </span><span>  </span><span>  </span><span>  </span><span>  </span><span>  </span><span>  </span>
0010 <span>A0</span> <span>A1</span> <span>A2</span> <span>A3</span> <span>A4</span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span>
0020 <span>b0</span> <span>B1</span> <span>B2</span> <span>B3</span> <span>B4</span> <span>B5</span> <span>B6</span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span>
...
0060 <span>FF</span> <span>FF</span> <span>FF</span> <span>FF</span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span> <span>  </span>
</code>
</pre>
```
# TODO

- Figure out how to position the SVG edges
- Turn this into a markedjs extension. There's a template project out there already...
