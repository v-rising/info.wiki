Type: RoofInstanceTypeId


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofInstanceTypeId
	System.Boolean Equals(ProjectM.Roofs.RoofInstanceTypeId other)

		if (constant2 == constant1)

		    if (this.BlobTypeRotation == constant3)

		        if (this.RoofCategoryType == constant3)
		            ProjectM.PrefabGUID northOrnament = this.NorthOrnament

		            System.Boolean boolean = ProjectM.PrefabGUID.op_Equality(northOrnament, other) //(PrefabGUID guid1, PrefabGUID guid2)

		            if (boolean != False)
		                ProjectM.PrefabGUID southOrnament = this.SouthOrnament

		                [instruction error - managed method being called is null]

		                if (boolean != False)
		                    ProjectM.PrefabGUID eastOrnament = this.EastOrnament

		                    [instruction error - managed method being called is null]

		                    if (boolean != False)
		                        ProjectM.PrefabGUID westOrnament = other.WestOrnament
		                        ProjectM.PrefabGUID westOrnament2 = this.WestOrnament

		                        System.Boolean boolean2 = ProjectM.PrefabGUID.op_Equality(westOrnament2, westOrnament) //(PrefabGUID guid1, PrefabGUID guid2)
		                        return boolean2
		                    endif
                            
		                    ulong local13 = 0
		                    return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofInstanceTypeId
	System.Int32 GetHashCode()

		Unity.Physics.ColliderType type = base.Type
		System.Byte local4 = type.value__

		[instruction error - managed method being called is null]
		System.Byte local6 = type.value__

		[instruction error - managed method being called is null]
		System.Int64 local7 = constant2 * 31
		local7 += local6
		System.Int64 local8 = local7 * 31
		type += local8
		return type



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofInstanceTypeId
	System.Boolean Equals(System.Object obj)
		ProjectM.PrefabGUID westOrnament = this.WestOrnament

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Roofs.RoofInstanceTypeId>()
		return boolean


