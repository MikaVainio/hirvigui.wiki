# Kaaviot

```python
import plotly.graph_objects as charts

# Labels for the sankey chart (from a view)
sourceLabels = ['Hirvi', 'Peura']
targetLabels = ['Ryhmä 1', 'Ryhmä 2', 'Ryhmä 3']
labels = sourceLabels + targetLabels
print(labels)

# Data from the database view
dBdata = [('Hirvi', 'Ryhmä 1', 100),
    ('Hirvi', 'Ryhmä 2', 200),
    ('Hirvi', 'Ryhmä 3', 100),
    ('Peura', 'Ryhmä 2', 50)
    ]

sourceColors = ['rgba(128, 128, 128, 0.75)', 'rgba(150, 50, 128, 0.75)' ]
rows = len(dBdata)
print(rows)
# Empty lists for label indexses and values
sankeySources = []
sankeyTargets = []
sankeyValues = []

# Create Indexes for sankey chart
for row in dBdata:
    tupleSource = row[0]
    tupleTarget = row[1]
    tupleValue = row[2]
    sourceIx = labels.index(tupleSource)
    targetIx = labels.index(tupleTarget)
    sankeySources.append(sourceIx)
    sankeyTargets.append(targetIx)
    sankeyValues.append(tupleValue)

print(sankeySources)

figure = charts.Figure(data=[charts.Sankey(
    node = dict(
      pad = 15,
      thickness = 20,
      line = dict(color = "black", width = 0.5),
      label = labels,
      color = ['rgba(128, 128, 128, 1)', 'burlyWood']
    ),
    link = dict(
      source = sankeySources, # indices correspond to labels, eg A1, A2, A1, B1, ...
      target = sankeyTargets,
      value = sankeyValues,
      color = ['rgba(255,255,0,100)', "burlywood", "teal"]
  ))])

figure.update_layout(title_text="Lihanjakotilanne", font_size=24)
figure.show()


```

![image](https://user-images.githubusercontent.com/24242044/204810034-5a683857-0785-416a-9026-30ced20fef85.png)


Kirjastosta on vaikea saada tietoa siitä, miten värejä kuuluisi käyttää. Myöskaan `docstring`-ohje ei kerro värien käytöstä. Virheimoitukset on kuitenkin koodattu huolellisesti ja soveltuvat arvot selviävät, kun kirjoittaa esim. vihreellisen värin nimen ja saa aikaan virhetilanteen:

```
The 'color' property is a color and may be specified as:
      - A hex string (e.g. '#ff0000')
      - An rgb/rgba string (e.g. 'rgb(255,0,0)')
      - An hsl/hsla string (e.g. 'hsl(0,100%,50%)')
      - An hsv/hsva string (e.g. 'hsv(0,100%,100%)')
      - A named CSS color:
            aliceblue, antiquewhite, aqua, aquamarine, azure,
            beige, bisque, black, blanchedalmond, blue,
            blueviolet, brown, burlywood, cadetblue,
            chartreuse, chocolate, coral, cornflowerblue,
            cornsilk, crimson, cyan, darkblue, darkcyan,
            darkgoldenrod, darkgray, darkgrey, darkgreen,
            darkkhaki, darkmagenta, darkolivegreen, darkorange,
            darkorchid, darkred, darksalmon, darkseagreen,
            darkslateblue, darkslategray, darkslategrey,
            darkturquoise, darkviolet, deeppink, deepskyblue,
            dimgray, dimgrey, dodgerblue, firebrick,
            floralwhite, forestgreen, fuchsia, gainsboro,
            ghostwhite, gold, goldenrod, gray, grey, green,
            greenyellow, honeydew, hotpink, indianred, indigo,
            ivory, khaki, lavender, lavenderblush, lawngreen,
            lemonchiffon, lightblue, lightcoral, lightcyan,
            lightgoldenrodyellow, lightgray, lightgrey,
            lightgreen, lightpink, lightsalmon, lightseagreen,
            lightskyblue, lightslategray, lightslategrey,
            lightsteelblue, lightyellow, lime, limegreen,
            linen, magenta, maroon, mediumaquamarine,
            mediumblue, mediumorchid, mediumpurple,
            mediumseagreen, mediumslateblue, mediumspringgreen,
            mediumturquoise, mediumvioletred, midnightblue,
            mintcream, mistyrose, moccasin, navajowhite, navy,
            oldlace, olive, olivedrab, orange, orangered,
            orchid, palegoldenrod, palegreen, paleturquoise,
            palevioletred, papayawhip, peachpuff, peru, pink,
            plum, powderblue, purple, red, rosybrown,
            royalblue, rebeccapurple, saddlebrown, salmon,
            sandybrown, seagreen, seashell, sienna, silver,
            skyblue, slateblue, slategray, slategrey, snow,
            springgreen, steelblue, tan, teal, thistle, tomato,
            turquoise, violet, wheat, white, whitesmoke,
            yellow, yellowgreen
      - A list or array of any of the above
```