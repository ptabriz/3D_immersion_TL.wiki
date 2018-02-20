#### 1. Installing and setting up Tangible landscape addon in Blender
  * Download the repository as a Zip file
  * Create a folder in your hard drive where the Blender file would reside (eg., D:\coupling)
  * Create two sub-directories of ``"Watch"`` and ``"scratch"`` (case sensitive) inside the folder created in the previous step.
  * Open Blender ``user preferences`` (Alt + Ctrl + U) > Go to ``add-ons`` tab > ``Install from file`` (bottom center of the panel) > locate the zipfile > press enter
  * Select on the addon to activate it.
  * In the ``Preferences`` tab > ``Coupling folder`` > browse and locate TL_coupling folder (e.g, D:/TL_coupling)
  * In the ``Coordinate reference system`` field type-in the 4 digit EPSG code related to your GIS dataset. The provided examples use 3358.
  * Click on ``Save User Settings`` on the bottom left corner of user preferences
#### 2. Installing and setting up Blender virtual_reality_viewport addon
  * Install and activate BlenderGIS addon (for detailed instruction see [BlenderGIS wiki](https://github.com/domlysz/BlenderGIS/wiki/Install-and-usage))
  * Go to ``Preferences`` > ``BlenderGIS preferences`` > ``Spatial reference system`` > add your EPSG 4 digit code and a description  (e.g., 3358 , NAD 1983)
  * From the ``Import/Export panel`` deactivate ``Adjust 3D view`` and ``Force textured solid shading``.
  * Click on ``Save User Settings`` on the bottom left corner of user preferences
#### 3. Installing and setting up Blender virtual_reality_viewport addon
  * Install and activate VR addon (for detailed instruction see [addon installation guide](https://github.com/dfelinto/virtual_reality_viewport))
  * Click on ``Save User Settings`` on the bottom left corner of user preferences
#### 4. Optimizing the blender scene
In this step we adjust system settings to optimize the viewport rendering performance.
  * In the ``Blender User Preferences`` > ``System`` :
    * In ``General`` section > adjust ``DPI``to increase/decrease icon size based on your preferences and monitor resolution.
    * In ``OpenGL``section > deactivate ``Mipmaps`` , ``GPU Mipmap Generation``, and ``16Bit Float Textures``
    * Set ``Selection`` to Automatic
    * Set ``Anistropic filtering`` to Off
    * Set ``Window Draw Method`` to Automatic and No MultiSample
    * Deactivate ``Text Anti-aliasing``
    * In ``Texture`` section set ``Texture limit size`` to Off
    * Set ``Images Draw Method`` to GLSL
  * Click on ``Save User Settings`` on the bottom left corner of user preferences
## Real-time modeling example
For testing the real-time modeling you can manually copy sample geospatial data from test folder to the watch folder.  
* Inside the test folder you can find the following sample data are provided:
  * Terrain raster (terrain.tif)
  * Water raster (water.tif)
  * Multiple vantage points (vantage.shp)
  * 4 tree patches (patch_class1.png, patch_class2.png, patch_class3.png, patch_class2.png)
  * Trail (trail.shp)
* Download the modeling3D.Blend from [here](https://mfr.osf.io/render?url=https://osf.io/dmg37/?action=download%26mode=render).
* Open modeling3D.Blend
* Locate Tangible landscape panel from ``Toolshelf`` and click on ``Turn on Watch mode``
* Copy the test files in one by one starting with the terrain to the ``Watch folder``.
* Cancel Watch mode at anytime using Right-click or Scape while mouse cursor is in 3D views
* Toggle Maximize view using ``Ctrl + Up`` or full screen using ``Alt + F10``
