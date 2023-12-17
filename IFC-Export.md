# IFC export

The IFC export tool exports a Sketchup model to [IFC format](https://ifc43-docs.standards.buildingsmart.org/).

The settings menu has a number of options that change the export.

![Settings menu](https://github.com/BIM-Tools/SketchUp-IFC-Manager/blob/master/docs/settings.png?raw=true)

## Basic settings that determine _what_ to export:
Both normally turned off.
- [ ] Export hidden objects (instead of what is visible in the current view)
- [ ] Export using model axes transformation (instead of Sketchup internal origin)

## Different export use cases
### Basic IFC model with the best chance of compatibility with other applications:
- [x] IFC version: **IFC 2x3**
- [x] Export classifications
- [x] Export tags/layers as IFC layers
- [x] Export materials
- [x] Export colors
- [x] Geometry type: **Brep**
- [ ] Improve export speed by using fake GUID's
- [x] Export dynamic attributes
- [x] Export IFC Type products
- [ ] Export IFC Type properties
- [x] Export IFC mapped items
- [ ] Export textures
- [ ] Export double sided faces
- [x] Add 'Classification' suffix to all classifications

### IFC model with textures:
- [x] IFC version: **IFC4**
- [x] Export classifications
- [x] Export tags/layers as IFC layers
- [x] Export materials
- [x] Export colors
- [x] Geometry type: **Tesselation**
- [ ] Improve export speed by using fake GUID's
- [x] Export dynamic attributes
- [x] Export IFC Type products
- [ ] Export IFC Type properties
- [x] Export IFC mapped items
- [x] Export textures
- [ ] Export double sided faces
- [x] Add 'Classification' suffix to all classifications