# Classes

### Screw
* **Number** screwR
* **Number** capR
* **Number** capH
* **Number** insertH
* **Number** insertR

### CubeSize
* **Number** size
* **Number** d
* **Number** faceGap
* **Screw** screw
* **Number** fullSize = size + 4*d
* **Number** faceSize = size + 2*d

# Constants

```js
defaultScrew	= Screw( screwR = 1.75, capR = 3, capH = 2.5, insertH = 5, insertR = 2 )
```

```js
defaultCubeSize	= CubeSize( size = 40, d = 7, faceGap = 0.4, screw = defaultScrew )
```

# Parts

### uFace
<table>
<tr>
	<td> [[/images/parts/uFace.png|uFace|width=300px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>

### uCube
<table>
<tr>
	<td> [[/images/parts/uCube.png|uFace|width=300px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>