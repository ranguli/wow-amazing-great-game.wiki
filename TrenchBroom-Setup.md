
## Enabling textures in TrenchBroom


### Enabling textures in subdirectories)

By default, it seems like TrenchBroom only sees textures in the root texture directory `assets/textures`. In order for textures in subdirectories (i.e `assets/textures/main`) to show up in TrenchBroom, select the *Face* tab in the *Inspector*. 

![image](https://github.com/user-attachments/assets/cabc24dd-7150-49c5-b689-55b520735793)


In the *Texture Browser* pane, select the *Settings* toggle to switch to the Texture Browser's settings. 

![image](https://github.com/user-attachments/assets/520c6f09-ceed-45d7-a73b-22d3dca62120)





Here you will see two columns, one called *Available*, and one called *Enabled*. The *Available* column will show all texture sub-directories (for example `textures/foo`). To enable one of these texture sub-directories, double click the entry in the `Available` column, and it will be moved to the *Enabled* column. In The Texture Browser pane, click the *Browser* toggle again to return the Texture Browser to normal. The new textures should now be immediately visible. If not, it may be worth trying to *Reload Texture Collections* with the `F5` key or going to `File > Reload Texture Collections`. 

![image](https://github.com/user-attachments/assets/4e9e7af4-e782-4442-b8d4-cefe1f3e8204)
