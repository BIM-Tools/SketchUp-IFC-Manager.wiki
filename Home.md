# Welcome to the SketchUp-IFC-Manager wiki!
![Sketchup IFC Manager Toolbar](https://raw.githubusercontent.com/BIM-Tools/SketchUp-IFC-Manager/master/docs/toolbar.png)

SketchUp-IFC-Manager is an extension that helps you to add more useful information to IFC models created with SketchUp..
It’s created around the dutch “BIM basis ILS” initiative that tries to achieve a basic
Information delivery specification for the dutch building industry (http://www.bimloket.nl/BIMbasisILS)
  
Features added to SketchUp:

![Edit IFC properties](https://github.com/BIM-Tools/SketchUp-IFC-Manager/blob/master/src/bt_ifcmanager/images/IfcEdit_large.png?raw=true)
**Edit IFC properties window:**
 * classify sketchup components as IFC entities
 * classify sketchup components with NL-SfB codes
 * Edit Sketchup properties for name, material and layer

![Paint properties](https://github.com/BIM-Tools/SketchUp-IFC-Manager/blob/master/src/bt_ifcmanager/images/PaintProperties_large.png?raw=true)
**[Paint properties tool](https://github.com/BIM-Tools/SketchUp-IFC-Manager/wiki/Paint-properties-tool):**
* clone all mentioned properties from one component to another.

![IFC export](https://github.com/BIM-Tools/SketchUp-IFC-Manager/blob/master/src/bt_ifcmanager/images/IfcExport_large.png?raw=true)
**[IFC Export tool](https://github.com/BIM-Tools/SketchUp-IFC-Manager/wiki/IFC-Export):**
* exports the model to IFC, including all mentioned properties.

![IFC import](https://github.com/BIM-Tools/SketchUp-IFC-Manager/blob/master/src/bt_ifcmanager/images/IfcImport_large.png?raw=true)
**IFC import**

Calls the internal Sketchup IFC importer to open an IFC model and clean and restructure it for usablility.
 * merges coplanar faces: tries to convert the triangular meshes from the internal importer to polygonal faces which makes models easier to edit.
 * explode the outer IFC-file component
 * explode the IFC project component: IFC project should normally be the file level, only a single project is allowed in IFC.
 * create layers for all IFC classes found in the model and assign objects
 * improve component definition names: take the name from the instance(without the IFC class prefix) and set that as component definition name instead of the GUID.

![Settings](https://github.com/BIM-Tools/SketchUp-IFC-Manager/assets/4561580/2b84d2fd-c22a-4818-8680-85886ecdf8ab)
**Settings**

Settings menu

also see: [IFC-Export](https://github.com/BIM-Tools/SketchUp-IFC-Manager/wiki/IFC-Export)
