**QGIS Print Layouts** are primarily used to create printable charts, whether for sectors or other aerodrome ground features. They allow a map canvas to be easily displayed directly from the QGIS project alongside auxiliary text, frames, extra text callouts, legends, etc. The layout can be exported as a PDF or PNG file afterwards.

<img alt="image" src="https://github.com/user-attachments/assets/a9daa223-5fe7-4607-976d-819eb3afc0ca" />

Please be aware that it is recommended to implement dependable map features (such as sector vertical boundaries) in the QGIS project canvas first and foremost, and then add other 'undoable' features to the layout. In other words, keep the print layout simple and avoid overloading it with data that has to be updated manually. This will reduce the workload enormously.

# Contents of the Print Layouts

A typical print layout contains the following items:

<img width="409" height="318" alt="image" src="https://github.com/user-attachments/assets/4acbb209-e06f-4a0e-bffb-13fb94d80cf0" />

- reference frame
- main frame
- labels such as "NOT FOR NAVIGATIONAL USE" and AIRAC
- extra text callouts that weren't possible to place in the project map canvas
- map canvas

The Reference Frame is a QoL item that is used to optimally position the primary chart features at the centre of the canvas:

<img alt="image" src="https://github.com/user-attachments/assets/4592a22d-869a-4dfe-aa47-ea508786c0d8" />

As the name implies, extra text callouts are used to draw secondary callouts, as QGIS does not allow more than one callout to be drawn per label on the canvas:

<img alt="image" src="https://github.com/user-attachments/assets/1672ae9f-c3dd-4c62-ac5c-0af9264bcdf3" />

# Properties of the Map Canvas

It's important to correctly setup the main properties of the map canvases. The properties used in the chart's creation include map extends, map scale, layers:

<img alt="image" src="https://github.com/user-attachments/assets/f57835e6-faeb-4a48-9a10-8a0fb0c96958" />

Map extends and scale (basically the view of the map) can be change with this tool:

<img alt="image" src="https://github.com/user-attachments/assets/539b5aaa-1f43-4795-93ae-cd0cef599f9d" />

Map layers can be defined through the "Lock layers" property. All you have to do is to enter a list of the project layers separated by `|` into this window:

<img alt="image" src="https://github.com/user-attachments/assets/7999251e-281e-4499-8a50-6f8a6099a16d" />
<img alt="image" src="https://github.com/user-attachments/assets/0c6b0840-feba-427e-b5d0-36ae1ddd99d2" />

A typical sector chart includes primary and secondary sectors, sector labels, aerodromes and runways, for example. It is important to note that the order also defines the drawing order (first at foreground, last at background).

# Page size

While the size of the print layout can be set arbitrarily, it is recommended that certain page ratios are chosen to maintain a standard look. EDGG charts currently use ratios 1:1, 3:2, 2:1.


