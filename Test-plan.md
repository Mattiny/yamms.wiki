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
Setup: 
<ul>
<li>1 MultiScatter, Amount = 5000, </li>
<li>1 MultiScatterItem + PMDropOnCollider, </li>
<li>1 Collision Object</li>
</ul>
Test: Generate<br><br>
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
Setup:
<ul>
<li> 1 MultiScatter, Amount = 5000, </li>
<li>1 MultiScatterItem + PMFlat</li>
</ul>
Test: Generate<br><br>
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
Setup: 
<ul>
<li>1 MultiScatter, Amount = 5000, </li>
<li>1 MultiScatterItem + PMFloating, min max height = 50</li>
</ul>
Test: Generate<br><br>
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
Setup:
<ul>
<li>1 MultiScatter, Amount = 5000, </li>
<li>1 MultiScatterItem + PMPolygon</li>
</ul>
Test: Generate<br><br>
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
Setup: 
<ul>
<li>1 MultiScatter, Amount = 5000, </li>
<li>1 MultiScatterItem + PMPolygonOnCollider, </li>
<li>1 Collision Object</li>
</ul>
Test: Generate<br><br>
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
Setup:
<ul> 
<li> 1 MultiScatter, Amount = 5000</li>
<li>  MultiScatterItem (a) + PMDropOnCollider (Percentage = 98)</li>
<li>  1 MultiScatterItem (b) + PMDropOnCollider (Percentage = 2) </li>
<li>  1 Collision Object</li>
</ul>
Test: Generate<br><br>
Expected: Instances are dropped on collider in the whole area of the polygon. 98% of instances are MultiScatterItem (a), 2% of instances are MultiScatterItem (b).
</td>
<td>
Instances are dropped on collider in the whole area of the polygon. 98% of instances are MultiScatterItem (a), 2% of instances are MultiScatterItem (b).
</td>
<td>
Passed
</td>
</tr>


<tr>
<td>2</td>
<td><b>2 MultiScatterItems, different placement modes</b><br>
Setup:
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem (a) + PMDropOnCollider (Percentage = 50),</li>
<li> 1 MultiScatterItem (b) + PMFlat (Percentage = 50), </li>
<li> 1 Collision Object</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatterItem a are dropped on collider in the whole area of the polygon with an amount of 50%. 
Instances of MultiScatterItem (b) are dropped on a plane are in the whole area of the polygon with an amount of 50%.
</td>
<td>
Instances of MultiScatterItem (a) are dropped on collider in the whole area of the polygon with an amount of 50%. 
Instances of MultiScatterItem (b) are dropped on a plane are in the whole area of the polygon with an amount of 50%.
</td>
<td>
Passed
</td>
</tr>



</table>



## Exclude areas

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>2 MultiScatterItems, 1 default exclude area</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem (a) + PMDropOnCollider (Percentage = 50),</li>
<li> 1 MultiScatterItem (b) + PMFlat (Percentage = 50), </li>
<li> 1 Collision Object</li>
<li> 1 Exclude area (child of MultiScatter), Polygon area intersecting with MultiScatter polygon area
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter (a) are dropped on collider with an amount of 50%. 
Instances of MultiScatter (b) are dropped on a plane area with an amount of 50%. 
All instances (a and b) are located inside the MultiScatter polygon area, but NOT inside the exclude area.
</td>
<td>
Instances of MultiScatter (a) are dropped on collider with an amount of 50%. 
Instances of MultiScatter (b) are dropped on a plane area with an amount of 50%. 
All instances (a and b) are located inside the MultiScatter polygon area, but NOT inside the exclude area.
</td>
<td>
Passed
</td>
</tr>




<tr>
<td>2</td>
<td><b>2 MultiScatterItems, 2 Exclude areas, 1 MultiScatterItem uses 1 specific exclude area</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem (a) + PMDropOnCollider (Percentage = 50),</li>
<li> 1 MultiScatterItem (b) + PMFlat (Percentage = 50), assigned MultiScatterExclude (d) </li>
<li> 1 Collision Object</li>
<li> 1 MultiscatterExclude (c) (child of MultiScatter), Polygon area intersecting with MultiScatter polygon area</li>
<li> 1 MultiScatterExclude (d) (child of MultiScatter), Polygon area intersecting with MultiScatter polygin area</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter a are dropped on collider with an amount of 50%. 
Instances of MultiScatter b are dropped on a plane area with an amount of 50%. 
All instances (a) are located inside the MultiScatter polygon area, but NOT inside both exclude areas.
All instances (b) are located inside the MultiScatter polygon area, but NOT inside exclude area (d) but there are instances in exclude area (c).
</td>
<td>
Instances of MultiScatter (a) are dropped on collider with an amount of 50%. 
Instances of MultiScatter (b) are dropped on a plane area with an amount of 50%. 
All instances (a) are located inside the MultiScatter polygon area, but NOT inside both exclude areas.
All instances (b) are located inside the MultiScatter polygon area, but NOT inside exclude area (d) but there are instances in exclude area (c).
</td>
<td>
Passed
</td>
</tr>

</table>


## PMFlat Details

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>PMFlat Random rotation - off</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: disabled</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are exactly the same.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are exactly the same.
</td>
<td>
Passed
</td>
</tr>




<tr>
<td>2</td>
<td><b>PMFlat Random rotation - max rotation y-axis</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: max rotation y-axis = 45</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the y-axis only between 0 and 45 degrees.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the y-axis only between 0 and 45 degrees.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>3</td>
<td><b>PMFlat Random rotation - y-axis: full rotation</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: max rotation y-axis = 180, min rotation y-axis = -180</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the y-axis at any degree.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the y-axis at any degree.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>4</td>
<td><b>PMFlat Random rotation - x-axis: full rotation</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: max rotation x-axis = 180, min rotation x-axis = -180</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the x-axis at any degree.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the x-axis at any degree.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>5</td>
<td><b>PMFlat Random rotation - z-axis: full rotation</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: max rotation z-axis = 180, min rotation z-axis = -180</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the z-axis at any degree.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated on the z-axis at any degree.
</td>
<td>
Passed
</td>
</tr>

<tr>
<td>6</td>
<td><b>PMFlat Random rotation - full rotation</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random rotation: max rotation = 180, min rotation = -180 all axes</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated randomly on all axes.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances' orientation (rotation) are rotated randomly on all axes.
</td>
<td>
Passed
</td>
</tr>





<tr>
<td>7</td>
<td><b>PMFlat Random proportional scale</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random scale type: Proportional, Min proportional scale = 0.5, Max proportional scale = 1.5</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances are scaled proportionally at a minimum of 0.5 and a maximum of 1.5.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances are scaled proportionally at a minimum of 0.5 and a maximum of 1.5.
</td>
<td>
Passed
</td>
</tr>



<tr>
<td>8</td>
<td><b>PMFlat Random unproportional scale - x-axis</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random scale type: Unproportional, Min unproportional scale x-axis = 0.5, Max unproportional scale x-axis = 5.0</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at x-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at x-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Passed
</td>
</tr>


<tr>
<td>9</td>
<td><b>PMFlat Random unproportional scale - y-axis</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random scale type: Unproportional, Min unproportional scale y-axis = 0.5, Max unproportional scale y-axis = 5.0</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at y-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at y-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Passed
</td>
</tr>



<tr>
<td>10</td>
<td><b>PMFlat Random unproportional scale - z-axis</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), Random scale type: Unproportional, Min unproportional scale z-axis = 0.5, Max unproportional scale z-axis = 5.0</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at z-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Instances of MultiScatter are dropped on plane area.
All instances are scaled unproportionally only at z-axis at a minimum of 0.5 and a maximum of 5.0.
</td>
<td>
Passed
</td>
</tr>


<tr>
<td>11</td>
<td><b>PMFlat - density map</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFlat (Percentage = 100), assigned density map with black, white and gray areas.</li>
</ul>
Test: Scale, rotate (on y-axis) and position the PMFlat so that the density map fills the whole area of the MultiScatter polygon plane. Generate.<br><br>
Expected: Instances of MultiScatter are dropped on plane area.
<ul>
<li> Areas colored white show full density.</li>
<li> Areas colored black show no instances.</li>
<li> Areas colored gray show only a light density (only few instances)</li>
<li> Density matches the density map although the density map has been scaled and rotated.
</ul>
</td>
<td>
Instances of MultiScatter are dropped on plane area.
<ul>
<li> Areas colored white show full density.</li>
<li> Areas colored black show no instances.</li>
<li> Areas colored gray show only a light density (only few instances)</li>
<li> Density matches the density map although the density map has been scaled and rotated.
</ul>
</td>
<td>
Passed
</td>
</tr>
</table>





## PMFloating Details

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>PMFloating Min-Max Height</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> PMFloating (Percentage = 100), Min-Max Height = 50</li>
</ul>
Test: Generate<br><br>
Expected: Instances of MultiScatter are dropped inside the polygon area, floating in space, up to 50 units above and underneath the MultiScatter polygon plane.
</td>
<td>
Instances of MultiScatter are dropped inside the polygon area, floating in space, up to 50 units above and underneath the MultiScatter polygon plane.
</td>
<td>
Passed
</td>
</tr>

</table>
Other Details of PMFloating dont need to be tested. Rotation and scale are part of the abstract class "PlacmentMode" which already have been tested in the PMFlat tests.




## PMDropOnCollider Details

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>PMDropOnCollider Density Map</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> 1 Collision object</li>
<li> PMDropOnCollider (Percentage = 100), assigned density map with black, white and gray areas. </li>
</ul>
Test: Scale, rotate (on y-axis) and position the PMDropOnColider so that the density map fills the whole area of the MultiScatter polygon plane. Generate.<br><br>
Expected: Density map is projected onto the scene (when PMDropOnCollider has been scaled up and is large enough to reach objects in the scene). Instances of MultiScatter are dropped on plane area.
<ul>
<li> Areas colored white show full density.</li>
<li> Areas colored black show no instances.</li>
<li> Areas colored gray show only a light density (only few instances)</li>
<li> Density matches the density map although the density map has been scaled and rotated.
</ul>
</td>
<td>
Density map is projected onto the scene (when PMDropOnCollider has been scaled up and is large enough to reach objects in the scene). Instances of MultiScatter are dropped on plane area.
<ul>
<li> Areas colored white show full density.</li>
<li> Areas colored black show no instances.</li>
<li> Areas colored gray show only a light density (only few instances)</li>
<li> Density matches the density map although the density map has been scaled and rotated.
</ul></td>
<td>
Passed
</td>
</tr>



<tr>
<td>2</td>
<td><b>PMDropOnCollider Collision Mask</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 5000 </li>
<li> 1 MultiScatterItem</li>
<li> 1 Collision object set to collision mask 2</li>
<li> PMDropOnCollider (Percentage = 100), collision mask set to 2 </li>
</ul>
Test: Generate.<br><br>
Expected: Instances of MultiScatter are dropped on collision object with collision mask 2.
</td>
<td>
Instances of MultiScatter are dropped on collision object with collision mask 2.
</td>
<td>
Passed
</td>
</tr>

</table>
Other Details of PMDropOnCollider dont need to be tested. Rotation and scale are part of the abstract class "PlacmentMode" which already have been tested in the PMFlat tests.




## PMPolygon Details

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>PMPolygon - Random steps off, thickness 0</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 1000 </li>
<li> 1 MultiScatterItem</li>
<li> PMPolygon (Percentage = 100), Random steps: off, thickness: 0, no random rotation and scale </li>
</ul>
Test: Generate.<br><br>
Expected: 
<ul>
<li> Instances are located exactly on the MultiScatter polygon.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
<ul>
<li> Instances are located exactly on the MultiScatter polygon.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
Passed
</td>
</tr>



<tr>
<td>2</td>
<td><b>PMPolygon - Random steps on, thickness 0</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 1000 </li>
<li> 1 MultiScatterItem</li>
<li> PMPolygon (Percentage = 100), Random steps: on, thickness: 0, no random rotation and scale </li>
</ul>
Test: Generate.<br><br>
Expected: 
<ul>
<li> Instances are located exactly on the MultiScatter polygon.</li>
<li> Distances between instances are random.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
<ul>
<li> Instances are located exactly on the MultiScatter polygon.</li>
<li> Distances between instances are random.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
Passed
</td>
</tr>



<tr>
<td>3</td>
<td><b>PMPolygon - Random steps off, thickness 0.5</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 1000 </li>
<li> 1 MultiScatterItem</li>
<li> PMPolygon (Percentage = 100), Random steps: off, thickness: 0.5, no random rotation and scale </li>
</ul>
Test: Generate.<br><br>
Expected: 
<ul>
<li> Instances are located up to 0.5 units left and right sideways to the multiscatter polygon.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
<ul>
<li> Instances are located up to 0.5 units left and right sideways to the multiscatter polygon.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
Passed
</td>
</tr>
<table>



## PMPolygonOnCollider Details

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>PMPolygonOnCollider</b><br>
Setup: 
<ul> 
<li> 1 MultiScatter, Amount = 1000 </li>
<li> 1 MultiScatterItem</li>
<li> 1 Collision object
<li> PMPolygonOnCollider (Percentage = 100), Random steps: off, thickness: 0, no random rotation and scale </li>
</ul>
Test: Generate.<br><br>
Expected: 
<ul>
<li> Instances are located exactly underneath the MultiScatter polygon on the collision object.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
<ul>
<li> Instances are located exactly underneath the MultiScatter polygon on the collision object.</li>
<li> Distances between instances are the same for all instances.</li>
<li> Instances orientation is aligned to the MultiScatter polygon.</li>
</ul>
</td>
<td>
Passed
</td>
</tr>

</table>
Other Details of PMPolygonOnCollider dont need to be tested. Rotation and scale are part of the abstract class "PlacmentMode" which already have been tested in the PMFlat tests and polygon placement is tested in PMPolygon.





## Additional scene

<table>
<tr>
<th>Test step</th>
<th>Discription</th>
<th>Result</th>
<th>Status</th>
</tr>


<tr>
<td>1</td>
<td><b>Additional scene</b><br>
Setup: 
<ul> 
<li>A node (Node3D) has been added to the scene tree as target node.</li>
<li> 1 MultiScatter, Amount = 1000 </li>
<li> 1 MultiScatterItem (a) (Percentage=98)</li>
<ul>
<li>PMDropOnCollider</li>
</ul>

<li> 1 MultiScatterItem (b) (Percentage=2, Random rotation on y-axis at max 90 degrees)</li>
<ul>
<li>Additional scene enabled</li>
<li>Additional scene: scene is assigned to MultiScatterItem</li>
<li>PMDropOnCollider</li>
</ul>

<li> 1 Collision object</li>
</ul>
Test: Generate.<br><br>
Expected: 
<ul>
<li> All instances are generated within the MultiScatter polygon area, dropped onto the collision object.</li>
<li> 98% of instances are of MultiScatterItem (a).</li>
<li> 2% of instances are of MultiScatterItem (b).</li>
<li> MultiScatterItem (b) are rotated on y-axis up to 90 degrees.</li>
<li> Additional scene has been added 20 times (2% of 1000) to the target node in the scene tree.</li>
<li> Each additional scene is at the same position and rotated the same way as each instance of MultiScatterItem (b).</li>
</ul>
</td>
<td>
<ul>
<li> All instances are generated within the MultiScatter polygon area, dropped onto the collision object.</li>
<li> 98% of instances are of MultiScatterItem (a).</li>
<li> 2% of instances are of MultiScatterItem (b).</li>
<li> MultiScatterItem (b) are rotated on y-axis up to 90 degrees.</li>
<li> Additional scene has been added 20 times (2% of 1000) to the target node in the scene tree.</li>
<li> Each additional scene is at the same position and rotated the same way as each instance of MultiScatterItem (b).</li>
</ul>
</td>
<td>
Passed
</td>
</tr>

</table>

