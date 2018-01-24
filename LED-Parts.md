# Classes

### StarLED
* **Number** screwPosR
* **Number** w
* **Number** ledH
* **Number** starH

# Constants

```js
defaultLEDAperture = Aperture( shape = "circle", size = [1,1] );
```

```js
ledScrew = Screw( screwR = 1, capR = 2, capH = 1, insertH = 2, insertR = 1);
```

```js
defaultStarLED  = StarLED(screwPosR = 9.5, w = 20, ledH = 2.5, starH = 1.5);
```

# Parts

### uLEDFace
<table>
<tr>
	<td> [[/images/parts/uLEDFace.png|uLEDFace|width=300px]] </td>
	<td><ul>
		<li> <b>Numbere</b>  starGap <i>[ 1.5 ]</i> </li>
		<li> <b>CubeSize</b>  cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Number</b>  wireGrooveL  <i>[ 5  ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ ledScrew ]</i> </li>
		<li> <b>Number</b>  wireR  <i>[ 1 ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 1 ]</i> </li>
		<li> <b>Aperture</b>  aperture  <i>[ defaultLEDAperture ]</i> </li>
		<li> <b>Number</b>  apertureHeight  <i>[ 4 ]</i> </li>
		<li> <b>StarLED</b>  starLED  <i>[ defaultStarLED ]</i> </li>
	</ul></td>
</tr>
</table>

### uCollimatorFace
<table>
<tr>
	<td> [[/images/parts/uCollimatorFace.png|uCollimatorFace|width=300px]] </td>
	<td><ul>
		<li> <b>Number</b>  supportD  <i>[ 6 ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Number</b>  wireGrooveL  <i>[ 5 ]</i> </li>
		<li> <b>Number</b>  n  <i>[ 3 ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ ledScrew ]</i> </li>
		<li> <b>Number</b>  starGap  <i>[ 1.5 ]</i> </li>
		<li> <b>Number</b>  appertureHeight  <i>[ 4 ]</i> </li>
		<li> <b>Number</b>  wireR  <i>[ 1 ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 1 ]</i> </li>
		<li> <b>Aperture</b>  apperture  <i>[ defaultLEDAperture ]</i> </li>
		<li> <b>Lens</b>  lens  <i>[ defaultLens ]</i> </li>
		<li> <b>StarLED</b>  starLED  <i>[ defaultStarLED ]</i> </li>
	</ul></td>
</tr>
</table>