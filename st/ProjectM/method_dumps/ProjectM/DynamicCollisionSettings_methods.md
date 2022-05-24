Type: DynamicCollisionSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.DynamicCollisionSettings
	System.Single GetRadius(System.Single defaultBaseRadius)
		System.Single radiusOverride = this.RadiusOverride
		ulong local3 = 0

		if (local3 <= radiusOverride)
		    defaultBaseRadius = radiusOverride
		endif
        
		return defaultBaseRadius


