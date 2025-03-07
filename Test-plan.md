V1.2.0

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>

<tr>
<td>1</td>
<td>Basic PMDropOnCollider<br>
Setup: 1 MultiScatter, Amount = 5000, 1 MultiScatterItem + PMDropOnCollider, 1 Collision Object<br>
Test: Generate<br>
Expected: Instances are dropped on collider in the whole area of the polygon.
</td>
<td>
Instances are dropped on collider in the whole area of the polygon.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>2</td>
<td>Basic PMDFlat<br>
Setup: 1 MultiScatter, Amount = 5000, 1 MultiScatterItem + PMFlat<br>
Test: Generate<br>
Expected: Instances are dropped on a plane in the whole area of the polygon.
</td>
<td>
Expected: Instances are dropped on a plane in the whole area of the polygon.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>3</td>
<td>Basic PMDFloating<br>
Setup: 1 MultiScatter, Amount = 5000, 1 MultiScatterItem + PMFloating, min max height = 50<br>
Test: Generate<br>
Expected: Instances are floating in the whole area of the polygon.
</td>
<td>
Instances are floating in the whole area of the polygon.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>4</td>
<td>Basic PMPolygon<br>
Setup: 1 MultiScatter, Amount = 5000, 1 MultiScatterItem + PMPolygon<br>
Test: Generate<br>
Expected: Instances all along the polygon.
</td>
<td>
Instances all along the polygon.
</td>
<td>
Passed
</td>
</tr>


<tr>
<td>5</td>
<td>Basic PMPolygonOnCollider<br>
Setup: 1 MultiScatter, Amount = 5000, 1 MultiScatterItem + PMPolygonOnCollider, 1 Collision Object<br>
Test: Generate<br>
Expected: Instances all dropped along the polygon on the collision object.
</td>
<td>
Instances all dropped along the polygon on the collision object.
</td>
<td>
Passed
</td>
</tr>

</table>