Type: MapZoneId


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneId
	System.Boolean Equals(ProjectM.Terrain.MapZoneId other)
		System.Byte zoneIndex = other.ZoneIndex

		[instruction error - managed method being called is null]

		if (zoneIndex == constant2)
		    return zoneIndex
		endif
        
		System.Byte zoneIndex2 = other.ZoneIndex
		System.Boolean local5 = this.ZoneIndex == zoneIndex2
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneId
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local3 =  * 0x23D8
		 += 3352388160
		 += local3
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneId
	System.Boolean Equals(System.Object obj)
		System.Byte zoneIndex = this.ZoneIndex

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.MapZoneId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneId
	static System.Boolean op_Inequality(ProjectM.Terrain.MapZoneId obj1, ProjectM.Terrain.MapZoneId obj2)
		System.Byte zoneIndex = obj2.ZoneIndex

		[instruction error - managed method being called is null]

		if (zoneIndex == constant2)
		    return True
		endif
        
		System.Byte zoneIndex2 = obj2.ZoneIndex
		System.Boolean local5 = obj1.ZoneIndex != zoneIndex2
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneId
	static System.Boolean op_Equality(ProjectM.Terrain.MapZoneId obj1, ProjectM.Terrain.MapZoneId obj2)
		System.Byte zoneIndex = obj2.ZoneIndex

		[instruction error - managed method being called is null]

		if (zoneIndex == constant2)
		    return zoneIndex
		endif
        
		System.Byte zoneIndex2 = obj2.ZoneIndex
		System.Boolean local5 = obj1.ZoneIndex == zoneIndex2
		return local5


