# Github readme formatting styles put together by me


> [!WARNING]
> Many of the styles here dont work during developemnt. Instead only on github. And this needs to be viewed in to see the right results.

## Text Formatting

| code                                                   | result                                             |
| ------------------------------------------------------ | -------------------------------------------------- |
| ` **This is bold text using asterisk**`                | **This is bold text using asterisk**               |
| `  __This is bold text using underscore__`             | **This is bold text using underscore**             |
| `   *This text is italicized using asterisk*`          | _This text is italicized using asterisk_           |
| `  _This text is italicized using underscore_`         | _This text is italicized using underscore_         |
| ` ~~This is text strikethrouh using tilde~~`           | ~~This is text strikethrouh using tilde~~          |
| `  **This text is _itallic_ and bold in same phrase**` | **This text is _itallic_ and bold in same phrase** |
| ` ***This text is _itallic_ and bold combined***`      | **_This text is *itallic* and bold combined_**     |
| ` This is a <sub>subscript</sub> text`                 | This is a <sub>subscript</sub> text                |
| `  This is a <sup>superscript</sup> text`              | This is a <sup>superscript</sup> text              |
| `  This is an <ins>underlined</ins> text`              | This is an <ins>underlined</ins> text              |
| ``  This is `inline` code using backticks``            | This is `inline` code using backticks              |
| ` $${\color{yellow}\text{This is centered and yellow}}$$`  | $${\color{yellow}\text{This is centered and yellow}}$$                |
| ` ${\color{green}\text{This is green}}$`             | ${\color{green}\text{This is green}}$  |
| ` <mark>This is highlighted</mark>`      | <mark>This is highlighted</mark>     |





<br>

## Horizontal rule
```md
***
___
--- 
```
***
___
--- 
<br>

## Quotes and Alerts

### Quote using blockquotes

```md
> This is a quote using blockquotes
```

> This is a quote using blockquotes

<br>

### Multilevel/fenced quotes
```md
> Asia
>> China
>>> Beijing
```
> Asia
>> China
>>> Beijing

### Multi-line code blocks using triple backticks (` ``` `)

````md
    ```
    git status
    git add .
    git commit -m "Commit message"
    ```
````

```
  git status
  git add .
  git commit -m "Commit message"
```

<br>

### Alerts

```md
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

<br>

### Diff

````md
```diff
- red line
+ green line
! orange line
# gray line
@@ purple line @@
```
````

```diff
- red line
+ green line
! orange line
# gray line
@@ purple line @@
```

<br>

## Colors

### Display colors using HEX, RGB, or HSL

> [!WARNING]
> this doesnt seem to be working anywhere. To check later

```md
`#0969DA`
`rgb(9, 105, 218)`
`hsl(212, 92%, 45%)`
```

`#0969DA`
`rgb(9, 105, 218)`
`hsl(212, 92%, 45%)`

<br>

## Headers

```
# H1
## H2
### H3
#### H4
##### H5
###### H6

Alt-H1
======

Alt-H2
------
```

# H1

## H2

### H3

#### H4

##### H5

###### H6

# Alt-H1

## Alt-H2

<br>

## Links

### Plain links

| name          | style                      | code                                                                                 | result                                                                            |
| ------------- | -------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| links         | inline                     | `[Normal Links with text](https://pages.github.com/)`                                | [Normal Links with text](https://pages.github.com/)                               |
|               | inline using html          | `<a href='https://pages.github.com/'>links using html</a>`                           | <a href='https://pages.github.com/'>links using html</a>                          |
|               | inline with arrow brackets | `<http://www.example.com> `                                                          | <http://www.example.com>                                                          |
|               | plain inline               | `http://www.example.com `                                                            | http://www.example.com                                                            |
|               | inline with title on hover | `[I'm an inline-style link with title](https://www.google.com "Google's Homepage") ` | [I'm an inline-style link with title](https://www.google.com "Google's Homepage") |
| section links |                            | `[Link to sections](#sample-section) `                                               | [Link to sections](#sample-section)                                               |

<br>

### Links with references

```
[reference-style link][Random Txt]
[Random Txt]: https://pages.github.com/
```

[reference-style link][Random Txt]

[Random Txt]: https://pages.github.com/

<br>

```
[numbers for reference-style link definitions][1]
[1]: http://slashdot.org
```

[numbers for reference-style link definitions][1]

[1]: http://slashdot.org

<br>

```
[just the reference]
[just the reference]:http://slashdot.org
```

[just the reference]

[just the reference]: http://slashdot.org

<br>

### Footnotes

```md
- Here is a simple footnote[^1].
- A footnote can also have multiple lines[^2].
- You can also use words, to fit your writing style more closely[^note].

[^1]: My reference.
[^2]:
    Every new line should be prefixed with 2 spaces.
    This allows you to have a footnote with multiple lines.

[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.
    This footnote also has been made with a different syntax using 4 spaces for new lines.
```

- Here is a simple footnote[^1].
- A footnote can also have multiple lines[^2].
- You can also use words, to fit your writing style more closely[^note].

[^1]: My reference.
[^2]:
    Every new line should be prefixed with 2 spaces.
    This allows you to have a footnote with multiple lines.

[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.
    This footnote also has been made with a different syntax using 4 spaces for new lines.

<br>

## Lists

### Unordered

```md
- Item 1

* Item 2

- Item 3
```

- Item 1
- Item 2

* Item 3
  <br>

### Ordered

```md
1.  First item
2.  Second item
3.  Third item
```

1. First item
2. Second item
3. Third item
   <br>

### Nested

```md
1. Main item
   - Sub-item
     - Sub-sub-item
```

1. Main item
   - Sub-item - Sub-sub-item
     <br>

### Task lists

```md
- [x] Completed task
- [ ] Pending task
```

- [x] Completed task
- [ ] Pending task
      <br>





## Media

| name             | code                                                                                      | results                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| emojis           | `:rocket: :tada:`                                                                         | :rocket: :tada:                                                                        |
| images           | ` ![Image links](https://myoctocat.com/assets/images/base-octocat.svg)`                   | ![Image links](https://myoctocat.com/assets/images/base-octocat.svg)                   |
| images with html | ` <img align="right" src='https://myoctocat.com/assets/images/base-octocat.svg' width=100 height=100/>` | <img align="right" src='https://myoctocat.com/assets/images/base-octocat.svg' width=100 height=100/> |
|video links|`<a href="http://www.youtube.com/watch?feature=player_embedded&v=YOUTUBE_VIDEO_ID_HERE" target="_blank"><img src="http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>`|<a href="http://www.youtube.com/watch?feature=player_embedded&v=YOUTUBE_VIDEO_ID_HERE" target="_blank"><img src="https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>|
||`[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)`|[![IMAGE ALT TEXT HERE](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png)](https://www.youtube.com/shorts/NsMKvVdEPkw)|
|embedded videos| `https://www.youtube.com/shorts/NsMKvVdEPkw`|https://www.youtube.com/shorts/NsMKvVdEPkw|

<br>

### Refernce style img

```md
Reference-style:
![alt text][image]
[image]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"
```

![alt text][image]

[image]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"

## Hide/escape content

### Hide content

```md
 <!-- This content will not appear in the rendered Markdown -->
```

<br>

### Escape Markdown formatting using `\`

```md
Let's rename \*our-new-project\* to \*our-old-project\*.
```

Let's rename \*our-new-project\* to \*our-old-project\*.

<br>

## Tables

### Tables without alignment

```md
| First Header | Second Header       |
| ------------ | ------------------- |
| Content Cell | Longer Content Cell |
| Content Cell | Longer Content Cell |
```

| First Header | Second Header       |
| ------------ | ------------------- |
| Content Cell | Longer Content Cell |
| Content Cell | Longer Content Cell |

<br>

### Tables with alignment

```md
| Left-aligned | Center-aligned | Right-aligned |
| :----------- | :------------: | ------------: |
| git status   |   git status   |    git status |
| git diff     |    git diff    |      git diff |
```

| Left-aligned | Center-aligned | Right-aligned |
| :----------- | :------------: | ------------: |
| git status   |   git status   |    git status |
| git diff     |    git diff    |      git diff |

<br>

### Styling and characters inside tables

```md
| Command      | Description    |
| ------------ | -------------- |
| `git status` | _itallic text_ |
| Backtick     | `              |
| Pipe         | \|             |
| `bold        | **bold text**  |
```

| Command      | Description    |
| ------------ | -------------- |
| `git status` | _itallic text_ |
| Backtick     | `              |
| Pipe         | \|             |
| `bold        | **bold text**  |

<br>

## Collapsed Sections

### Collapsed Section using `<details>`

````md
 <details>
 <summary>Click to expand</summary>

    This text is hidden by default and will be revealed when clicked.

    ### You can add a header

    You can add text within a collapsed section.

    You can add an image or a code block, too.

    ```ruby
    puts "Hello World"
    ```

  </details>
````

<details>
<summary>Click to expand</summary>

This text is hidden by default and will be revealed when clicked.

### You can add a header

You can add text within a collapsed section.

You can add an image or a code block, too.

```ruby
puts "Hello World"
```

</details>
<br>

### Collapsed Section Open by Default

```md
 <details open>
 <summary>Always visible section</summary>

This section starts open by default.

 </details>
```

<details open>
<summary>Always visible section</summary>

This section starts open by default.

</details>
<br>

## Diagrams and Mdodels

### Mermaid Diagram

````md
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
````

```mermaid
 graph TD;
     A-->B;
     A-->C;
     B-->D;
     C-->D;
```

<br>

### Check the Mermaid Version in Use

````md
```mermaid
info
```
````

```mermaid
 info
```

<br>

### GeoJSON Map

````md
```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "ID": 0
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -90,
              35
            ],
            [
              -90,
              30
            ],
            [
              -85,
              30
            ],
            [
              -85,
              35
            ],
            [
              -90,
              35
            ]
          ]
        ]
      }
    }
  ]
}
```
````

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "ID": 0
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -90,
              35
            ],
            [
              -90,
              30
            ],
            [
              -85,
              30
            ],
            [
              -85,
              35
            ],
            [
              -90,
              35
            ]
          ]
        ]
      }
    }
  ]
}
```

<br>

### TopoJSON Map

````md
```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [
      0.0005000500050005,
      0.00010001000100010001
    ],
    "translate": [
      100,
      0
    ]
  },
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {
            "prop0": "value0"
          },
          "coordinates": [
            4000,
            5000
          ]
        },
        {
          "type": "LineString",
          "properties": {
            "prop0": "value0",
            "prop1": 0
          },
          "arcs": [
            0
          ]
        },
        {
          "type": "Polygon",
          "properties": {
            "prop0": "value0",
            "prop1": {
              "this": "that"
            }
          },
          "arcs": [
            [
              1
            ]
          ]
        }
      ]
    }
  },
  "arcs": [
    [
      [
        4000,
        0
      ],
      [
        1999,
        9999
      ],
      [
        2000,
        -9999
      ],
      [
        2000,
        9999
      ]
    ],
    [
      [
        0,
        0
      ],
      [
        0,
        9999
      ],
      [
        2000,
        0
      ],
      [
        0,
        -9999
      ],
      [
        -2000,
        0
      ]
    ]
  ]
}
```
````

```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [
      0.0005000500050005,
      0.00010001000100010001
    ],
    "translate": [
      100,
      0
    ]
  },
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {
            "prop0": "value0"
          },
          "coordinates": [
            4000,
            5000
          ]
        },
        {
          "type": "LineString",
          "properties": {
            "prop0": "value0",
            "prop1": 0
          },
          "arcs": [
            0
          ]
        },
        {
          "type": "Polygon",
          "properties": {
            "prop0": "value0",
            "prop1": {
              "this": "that"
            }
          },
          "arcs": [
            [
              1
            ]
          ]
        }
      ]
    }
  },
  "arcs": [
    [
      [
        4000,
        0
      ],
      [
        1999,
        9999
      ],
      [
        2000,
        -9999
      ],
      [
        2000,
        9999
      ]
    ],
    [
      [
        0,
        0
      ],
      [
        0,
        9999
      ],
      [
        2000,
        0
      ],
      [
        0,
        -9999
      ],
      [
        -2000,
        0
      ]
    ]
  ]
}
```

<br>

### ASCII STL 3D Model

````md
```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```
````

```stl
 solid cube_corner
   facet normal 0.0 -1.0 0.0
     outer loop
       vertex 0.0 0.0 0.0
       vertex 1.0 0.0 0.0
       vertex 0.0 0.0 1.0
     endloop
   endfacet
   facet normal 0.0 0.0 -1.0
     outer loop
       vertex 0.0 0.0 0.0
       vertex 0.0 1.0 0.0
       vertex 1.0 0.0 0.0
     endloop
   endfacet
   facet normal -1.0 0.0 0.0
     outer loop
       vertex 0.0 0.0 0.0
       vertex 0.0 0.0 1.0
       vertex 0.0 1.0 0.0
     endloop
   endfacet
   facet normal 0.577 0.577 0.577
     outer loop
       vertex 1.0 0.0 0.0
       vertex 0.0 1.0 0.0
       vertex 0.0 0.0 1.0
     endloop
   endfacet
 endsolid
```

<br>

## Math Expressions

| name                                                         | code                                                                                                                  | result                                                                                                             |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| expression using delimiters`$`                               | `$\sqrt{3x-1}+(1+x)^2$`                                                                                               | $\sqrt{3x-1}+(1+x)^2$                                                                                              |
| expression inlineusing delimiters `$` and backticks          | `` $`\sqrt{3x-1}+(1+x)^2`$ ``                                                                                         | $`\sqrt{3x-1}+(1+x)^2`$                                                                                            |
| Block Mathematical Expressions Using `$$`                    | ` $$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$` | $$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$ |
| Display a Dollar Sign Inside a Math Expression Using `\`     | `` $`\sqrt{\$4}`$ ``                                                                                                  | $`\sqrt{\$4}`$                                                                                                     |
| Display Dollar Sign Outside a Math Expression Using `<span>` | `<span>$</span>100 in half, we calculate $100/2$`                                                                     | <span>$</span>100 in half, we calculate $100/2$                                                                    |

|

<br>

### Block Mathematical Expressions Using `math` Code Blocks

````md
**The Cauchy-Schwarz Inequality**

```math
\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
```
````

**The Cauchy-Schwarz Inequality**

```math
\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
```

## Credits

1. https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
2. https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting
3. https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet
