# Classes

### Lens
* **Number** f
* **Number** r
* **Number** minH
* **Number** maxH

### M12Lens
* **Number** f
* **Number** threadH
* **Number** headH
* **Number** headR

### PhotoLens
* **Number** ffd

### TMountAdapter
* **Number** r
* **Number** h

### LightGuide
* **Number** smallR
* **Number** bigR
* **Number** l

# Constants

```js
defaultLens = Lens(f = 25, r = 12.5, minH = 2, maxH = 5);
```

```js
defaultM12Lens = M12Lens(f = 5.4, threadH = 11, headH = 4, headR = 7.2);
```

```js
defaultPhotoLens = PhotoLens(ffd = 30);
```

```js
defaultTMountAdapter = TMountAdapter(r = 26, h = 6.6);
```

```js
defaultLightGuide = LightGuide(smallR = 2.6, bigR = 4.8, l = 20);
```

# Parts

### uLensFaceI
<table>
<tr>
	<td> [[/images/parts/uLensFaceI.png|uLensFaceI|width=300px]] </td>
	<td><ul>
		<li> <b>Lens</b>  lens  <i>[ defaultLens ]</i> </li>
		<li> <b>Aperture</b>  aperture  <i>[ defaultAperture ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>

### uLensFaceC
<table>
<tr>
	<td> [[/images/parts/uLensFaceC.png|uLensFaceC|width=300px]] </td>
	<td><ul>
		<li> <b>Lens</b>  lens  <i>[ defaultLens ]</i> </li>
		<li> <b>Aperture</b>  aperture  <i>[ defaultAperture ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>

### uM12LensFace
<table>
<tr>
	<td> [[/images/parts/uM12LensFace.png|uM12LensFace|width=300px]] </td>
	<td><ul>
		<li> <b>M12Lens</b>  lens  <i>[ defaultM12Lens ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ piCamScrew ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 1 ]</i> </li>
	</ul></td>
</tr>
</table>

### uTMountFace
<table>
<tr>
	<td> [[/images/parts/uTMountFace.png|uTMountFace|width=300px]] </td>
	<td><ul>
		<li> <b>Number</b>  h  <i>[ 4 ]</i> </li>
		<li> <b>TMountAdapter</b>  adapter  <i>[ defaultTMountAdapter ]</i> </li>
		<li> <b>CubeSize</b>  cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>wallT</b>  wallT  <i>[ 1 ]</i> </li>
	</ul></td>
</tr>
</table>

### uLightGuideFace
<table>
<tr>
	<td> [[/images/parts/uLightGuideFace.png|uLightGuideFace|width=300px]] </td>
	<td><ul>
		<li> <b>LightGuide</b>  lightGuide  <i>[ defaultLightGuide ]</i> </li>
		<li> <b>Lens</b>  lens  <i>[ defaultLens ]</i> </li>
		<li> <b>CubeSize</b>  cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 1  ]</i> </li>
	</ul></td>
</tr>
</table>