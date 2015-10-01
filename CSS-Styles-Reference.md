DesignSafe-CI uses a bootstrap-based theme, so for most styles you can simply follow the [documentation for bootstrap][1].

The following custom styles are implemented for DesignSafe:

# Colors

The following colors are used throughout the site, one color per major site section:

| Category/Section | Shorthand | Color   |
| ---------------- | --------- |------- |
| Research Workbench | `research` | #136ac9 | 
| Experimental Facilities | `ef` | #ca463e |
| NHERI Community | `community` | #6caa39 |
| Learning Center | `learning` | #a5a4a4 |

# Highlight colors

Text can be highlighted with each category's corresponding color using the highlight classes:

```
<span class="hl-research">Research</span>
```

Replacing with the appropriate category shorthand will apply that color.

The available classes are:

- `hl-research`
- `hl-ef`
- `hl-community`
- `hl-learning`

# Header Styles

DesignSafe "fancy" headers can be implemented with the following markup:

```
<h1 class="headline headline-research"><span class="hl-research">Research</span><br>Workbench</h1>
```

This will render a header like the following: TODO

For headers in each category color, simply replace `research` with the desired category shorthand to apply that color underline (and highlight.)

- `headline-research`
- `headline-ef`
- `headline-community`
- `headline-learning`

# Box styles

# Custom Icons




[1]: http://getbootstrap.com/css