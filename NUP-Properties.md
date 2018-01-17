Certain objects in RealFlight (e.g. landing gear and bomb bay doors) need special properties assigned to them to function properly. When designing in 3ds Max, these are set in the "User Defined" tab, and the names always start with "NUP_".

![Setting custom properties in 3ds Max](images/NUP_3dsMax.PNG)

With this addon, any custom properties of an object starting with "NUP_" automatically get exported as a 3ds Max user defined property.

![Setting custom properties in Blender](images/NUP_Blender.PNG)

If, for some reason, something else needs to be added into the 3ds Max user defined properties, a custom property named "UDP3DSMAX" can be created instead. Fill this parameter with a string of exactly what would be typed into the 3ds Max user defined property tab, using \r to signify a line break. In the above example, this parameter would be `NUP_MaxRotationY=85\rNUP_LandingGear=~CS_LG`. These two alternatives can be mixed, but do not define any particular NUP value more than once.

![Setting the 3ds Max user defined properties directly](images/UDP3DSMAX_direct_edit.PNG)
