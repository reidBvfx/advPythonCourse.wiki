Single Sided Mesh Creation:
***This tool is still under development. Changes and updates will happen weekly. ***

This tool creates a single sided mesh that is equidistant between both the inner and outer faces. 
The new single sided mesh will be named: [original name]_SIM.
It will also give you the calculated width of the object (given as a null object parented beneath the created object.) 

![](https://github.com/reidBvfx/advPythonCourse/blob/main/5_app/NullDistance.jpg)
Using Maya’s cloth sim works best with a single sided mesh, but the model you are using is double sided.
A double sided mesh can be divided into the inner faces, outer faces, and edge faces. 
![](https://github.com/reidBvfx/advPythonCourse/blob/main/5_app/innerOuterGeo.jpg)
To use this tool. 
Load in your desired mesh.
Then select all inner faces of the mesh and press “Load Inner Faces”
Select all outer faces(for faster creation, do not select edge faces) and press “Load Outer Faces”
Edit selections if needed
Press create mesh




Environment
 OS: Windows | Linux | Mac
 Software: Maya 






Tool Breakdown:

SSM_UI.py :
	Set up UI 

[duplicateInner.py](http://duplicateinner.py/) : 
duplicates and renames selected geo
deletes all faces except for those listed as inner faces

[getVertexInfo.py](http://getvertexinfo.py/) : 
takes list of inner and outer faces and converts them into list of vertices
find the mirrored face of an inner face
find matching vertices
move duplicated geos vertices to be equidistance between the inner and out faces


License
Available for use on non-commercial projects. Be sure to credit me in the project and documentation.

https://www.reidwarhola.com/