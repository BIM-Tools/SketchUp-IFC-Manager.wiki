# Settings
## Classification systems
Select which classification system(s) you want visible in the properties window (and added to the model)
## Export
These settings control how your model is exported to the IFC file format.
* **Export hidden objects** When enabled, all objects in your model will be exported, regardless of their hidden status or layer.
* **Export classifications:** If enabled, classifications assigned to objects will be exported as IfcClassification within the IFC file.
* **Export tags/layers as IFC layers:** This setting translates SketchUp tags and layers into IfcPresentationLayerAssignment within the IFC file.
* **Export materials:** Enables exporting material information to the IFC file as IfcMaterials.
* **Export colors:** If checked, color data from your model is included in the IFC export as color styling.
* **Improve export speed by using fake GUID's:** Checking enables faster export (with potential compatibility issues), using random identifiers; official IFC GUIDs are recommended.
* **Export dynamic attributes:** When enabled, dynamic component attributes that follow the required naming format are converted into IFC property sets.