# WebAR Starter

Three small augmented reality examples that run in a phone browser. Plain HTML, no app to install and no build step, so you can read each one in a few minutes and change it.

**[Open the live demo](https://chhavi-gg.github.io/webar-starter/)** on your phone.

| Before you start | |
| --- | --- |
| **Who it's for** | Beginners who want to see their own AR on a phone today |
| **Know first** | A little HTML |
| **Why it matters** | No app to install means people really try it. A poster or a business card can open it |
| **At the end** | A web page that puts a 3D object on a marker or on your floor |
| **Time and cost** | About 1 hour, free |

<table>
  <tr>
    <td width="33%" valign="top"><img src="docs/marker.jpg" alt="An orange box standing on a printed marker" /><br /><b><a href="1-marker.html">1. Marker</a></b><br />Attach a 3D object to a printed marker with AR.js</td>
    <td width="33%" valign="top"><img src="docs/tap.jpg" alt="The box has turned pink after three taps" /><br /><b><a href="2-tap.html">2. Tap</a></b><br />Make that object react when someone taps it</td>
    <td width="33%" valign="top"><img src="docs/place.jpg" alt="An orange stool" /><br /><b><a href="3-place.html">3. Place</a></b><br />Put a real-size object in a room, without a marker</td>
  </tr>
</table>

Pictures 1 and 2 were made with a drawn table instead of a real camera.

Scan this to open it on your phone:

<img src="docs/qr.svg" alt="QR code for the live demo" width="150" />

## Three ideas to try

- **Easy:** Change the shape and the colours.
- **Medium:** Replace the stool with your own 3D model, at its real size.
- **Harder:** Make an AR business card or poster, print it, and watch five people use it.

## Where this is used at work

Small brands, events and museums ask for phone AR that opens from a link or a QR code.

## Next step

See what a finished one looks like in [AR Furniture Configurator](https://github.com/chhavi-gg/ar-furniture-configurator), or go on with [the AR/VR path](https://github.com/chhavi-gg/xr-developer-roadmap).

## Two ways to do AR

![With a marker, or on the floor without one](docs/how.jpg)

A marker is the reliable choice for posters, packaging and classrooms, because it works on ordinary phones. Placing without a marker feels more natural, and suits furniture and products, but the phone must support it.

## Try it

1. Open the live demo on your phone and allow the camera.
2. For examples 1 and 2, show [marker.png](marker.png) on a second screen or print it. Keep the white border.
3. Point your camera at it.

Example 3 shows a normal 3D view on every device. The "Place it in my room" button appears only on phones that support browser AR.

## Run it on your laptop

```bash
git clone https://github.com/chhavi-gg/webar-starter.git
cd webar-starter
python -m http.server 8000
```

Open `http://localhost:8000`. Browsers allow the camera only on `localhost` or `https`, so opening the file by double-clicking will not work.

## Make it yours

- **Change the shape:** swap `<a-box>` for `<a-sphere>`, or load a model with `<a-entity gltf-model="url(stool.glb)">`.
- **Change the colours:** edit the `COLORS` list in `2-tap.html`.
- **Use your own product:** replace `stool.glb`. Export it in metres so it appears at its real size.

## When it does not work

| Problem | Try |
| --- | --- |
| "The camera did not start" | Allow the camera in your browser settings, and check that the address starts with `https` |
| Nothing appears on the marker | Add more light, avoid screen glare, keep the whole black frame in view |
| The object shakes | Hold the phone closer, or print the marker larger |
| No "Place it in my room" button | That phone or browser does not support it. Try Chrome on Android or Safari on iPhone |

## Built with

[A-Frame](https://aframe.io), [AR.js](https://ar-js-org.github.io/AR.js-Docs/) and [model-viewer](https://modelviewer.dev). The Hiro marker comes from the AR.js project.

## Licence

MIT. See [LICENSE](LICENSE).
