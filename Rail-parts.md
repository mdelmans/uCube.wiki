# Classes

### Rail
* **Number** size
* **Number** d
* **Number** gap

# Constants

thorlabsRail = Rail(size = 30, d = 6, gap = 0.2);

# Parts

### muRailFaceA
<table>
<tr>
	<td> [[/images/parts/muRailFaceA.png|muRailFaceA|width=300px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Rail</b>  rail  <i>[ thorlabsRail ]</i> </li>
	</ul></td>
</tr>
</table>

### muRailFaceT
<table>
<tr>
	<td> [[/images/parts/muRailFaceT.png|muRailFaceT|width=300px]] </td>
	<td><ul>
		<li> <b>CubeSize</b> cubeSize  <i>[ defaultCubeSize ]</i> </li>
		<li> <b>Rail</b>  rail  <i>[ thorlabsRail ]</i> </li>
	</ul></td>
</tr>
</table>

# Notes

Both parts can be used as modifiers for any uFace. For example,

```js
muRailFaceT(){
    uApertureFaceP();
}
```

would add rail clamps to `uApertureFaceP`.