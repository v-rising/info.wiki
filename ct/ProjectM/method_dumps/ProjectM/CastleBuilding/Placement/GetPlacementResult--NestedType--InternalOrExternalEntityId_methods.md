Type: InternalOrExternalEntityId


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId FromExternalEntity(Unity.Entities.Entity externalEntity)
		ulong local1 = 0
		externalEntity.Index = local1
		return externalEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId FromInternalEntity(System.Int32 internalEntityIndex)

		..ctor()
		ulong local2 = 0

		[instruction error - managed method being called is null]
		internalEntityIndex.m_value = local1
		return internalEntityIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	System.Boolean Equals(ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId other)
		  = this.

		if ( == null)

		    if (constant6 == constant5)
		        Unity.Entities.Entity externalEntity = this.ExternalEntity

		        System.Boolean boolean = .Equals(externalEntity) //(Entity entity)
		        return boolean
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		System.Int64 local2 = hashCode * 0x5AAAAAD7
		Unity.Entities.Entity externalEntity = this.ExternalEntity
		externalEntity -= local2
		return externalEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	static System.Boolean op_Equality(ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId x, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId y)
		  = x.

		if ( == null)

		    if ( == constant6)
		        Unity.Entities.Entity externalEntity = x.ExternalEntity

		        System.Boolean boolean = .Equals(externalEntity) //(Entity entity)
		        return boolean
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	static System.Boolean op_Inequality(ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId x, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId y)

		if ( == constant7)

		    if ( == local2)

		        System.Boolean boolean = .Equals()
		        return boolean
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
	System.String ToString()
		Unity.Entities.Entity externalEntity = this.ExternalEntity

		System.String string = System.String.Format()
		return string


