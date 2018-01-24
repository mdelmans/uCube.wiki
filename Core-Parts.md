# Classes

### Screw
* **Number** screwR
* **Number** capR
* **Number** capH
* **Number** insertH
* **Number** insertR

### CubeSize
* **Number** size [ _40_ ]
* **Number** d [ _7_ ]
* **Number** faceGap [ _0.4_ ]
* **Screw** screw [ defaultScrew ]
* **Number** fullSize [ _= size + 4*d_ ]
* **Number** faceSize [ _= size + 2*d_ ]

# Constants

```js
defaultScrew	= Screw( screwR = 1.75, capR = 3, capH = 2.5, insertH = 5, insertR = 2 )
defaultCubeSize	= CubeSize( size = 40, d = 7, faceGap = 0.4, screw = defaultScrew )
```

# Parts

## uFace
<table>
<tr>
	<td> [[/images/parts/uFace.png|uFace|width=500px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>

## uCube
<table>
<tr>
	<td> [[/images/parts/uCube.png|uFace|width=500px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
	</ul></td>
</tr>
</table>