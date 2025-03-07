# V1.2.0

## Basic instances

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>Basic PMDropOnCollider</b><br>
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
<td><b>Basic PMDFlat</b><br>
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
<td><b>Basic PMDFloating</b><br>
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
<td><b>Basic PMPolygon</b><br>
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
<td><b>Basic PMPolygonOnCollider</b><br>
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


## Multiple MultiScatterItems

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>2 MultiScatterItems, different percentage</b><br>
Setup: 1 MultiScatter, Amount = 5000, a) 1 MultiScatterItem + PMDropOnCollider (Percentage = 98), b) 1 MultiScatterItem + PMDropOnCollider (Percentage = 2), 1 Collision Object<br>
Test: Generate<br>
Expected: Instances are dropped on collider in the whole area of the polygon. 98% of instances are MultiScatterItem a, 2% of instances are MultiScatterItem b.
</td>
<td>
Instances are dropped on collider in the whole area of the polygon. 98% of instances are MultiScatterItem a, 2% of instances are MultiScatterItem b.
</td>
<td>
Passed
</td>
</tr>


<tr>
<td>2</td>
<td><b>2 MultiScatterItems, different placement modes</b><br>
Setup: 1 MultiScatter, Amount = 5000, a) 1 MultiScatterItem + PMDropOnCollider (Percentage = 50), b) 1 MultiScatterItem + PMFlat (Percentage = 80), 1 Collision Object<br>
Test: Generate<br>
Expected: Instances of MultiScatterItem a are dropped on collider in the whole area of the polygon with an amount of 50%. 
Instances of MultiScatterItem b are dropped on a plane are in the whole area of the polygon with an amount of 50%.
</td>
<td>
Instances of MultiScatterItem a are dropped on collider in the whole area of the polygon with an amount of 50%. 
Instances of MultiScatterItem b are dropped on a plane are in the whole area of the polygon with an amount of 50%.
</td>
<td>
Passed
</td>
</tr>



</table>



