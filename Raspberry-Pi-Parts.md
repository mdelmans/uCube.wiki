# Constants

```js
piScrew = Screw(screwR = 1.5, capR = 2, capH = 1, insertH = 5, insertR = 1.25); 
```

```js
piCamScrew = Screw(screwR = 1.25, capR = 1.5, capH = 1, insertH = 5, insertR = 1);
```

```js
rPi3Size = [49,58];
```

# Parts

### uCrossFrameFace
<table>
<tr>
	<td> [[/images/parts/uCrossFrameFace.png|uCrossFrameFace|width=300px]] </td>
	<td><ul>
		<li> <b>Number</b>  armL  <i>[ 10 ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Vector[2]</b>  size  <i>[ rPi3Size ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ defaultScrew ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 2 ]</i> </li>
		<li> <b>Number</b>  h  <i>[ 2 ]</i> </li>
	</ul></td>
</tr>
</table>

### uRaspberryPiFace
<table>
<tr>
	<td> [[/images/parts/uRaspberryPiFace.png|uRaspberryPiFace|width=300px]] </td>
	<td><ul>
		<li> <b>Number</b>  h  <i>[ 2 ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ piScrew ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>

### uRaspberryCam2Face
<table>
<tr>
	<td> [[/images/parts/uRaspberryCam2Face.png|uRaspberryCam2Face|width=300px]] </td>
	<td><ul>
		<li> <b>Number</b>  h  <i>[ 5 ]</i> </li>
		<li> <b>Screw</b>  screw  <i>[ piCamScrew ]</i> </li>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Number</b>  wallT  <i>[ 1 ]</i> </li>
	</ul></td>
</tr>
</table>