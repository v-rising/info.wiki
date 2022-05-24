Type: TooltipId


	Generated Pseudocode:

	Declaring Type: MapTooltip/TooltipId
	System.Boolean Equals(MapTooltip/TooltipId other)

		if (constant2 == constant1)
		    System.Byte zoneIndex = this.ZoneId.ZoneIndex

		    [instruction error - managed method being called is null]

		    if (zoneIndex != constant6)
		          = other.
		        System.Boolean local5 = this.IconId == zoneIndex
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: MapTooltip/TooltipId
	System.Boolean Equals(System.Object obj)
		ProjectM.Team pylonTeam = this.PylonTeam
		  = this.

		System.Boolean boolean = Equality.StandardEquals<MapTooltip/TooltipId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: MapTooltip/TooltipId
	static System.Boolean op_Inequality(MapTooltip/TooltipId obj1, MapTooltip/TooltipId obj2)

		if (constant2 == constant1)
		    System.Byte zoneIndex = obj1.ZoneId.ZoneIndex

		    [instruction error - managed method being called is null]

		    if (zoneIndex != constant6)
		          = obj2.
		        System.Boolean local5 = obj1.IconId != zoneIndex
		        return local5
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: MapTooltip/TooltipId
	static System.Boolean op_Equality(MapTooltip/TooltipId obj1, MapTooltip/TooltipId obj2)

		if (constant2 == constant1)
		    System.Byte zoneIndex = obj1.ZoneId.ZoneIndex

		    [instruction error - managed method being called is null]

		    if (zoneIndex != constant6)
		          = obj2.
		        System.Boolean local5 = obj1.IconId == zoneIndex
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: MapTooltip/TooltipId
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		System.Int32 hashCode = .GetHashCode()

		System.Int32 hashCode2 = .GetHashCode()

		[instruction error - managed method being called is null]
		hashCode2 += 2941652992
		System.Int64 local7 = hashCode * 0x23D8
		local7 += hashCode2
		System.Int64 local8 = local7 * 0x23D8
		System.Int64 local9 =  * 0x1CDDFA00
		local8 -= local9
		hashCode2 += local8
		return hashCode2


