Type: InternalTileModelBlockReasonData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData
	System.Void .ctor(ProjectM.CastleBuilding.Placement.BlockReason blockReason, System.Nullable`1<System.Int32> dependencyBlockerIndex, System.Nullable`1<Unity.Entities.Entity> blockReasonEntity, System.Nullable`1<ProjectM.Tiles.PlacementTypeData> blockRequirements, System.Nullable`1<ProjectM.Terrain.MapZoneId> mapZoneId)
		System.Boolean has_value = blockReasonEntity.has_value
		this.BlockReasonEntity.has_value = has_value
		this.BlockReason = blockReason
		this.DependencyBlockerIndex = dependencyBlockerIndex
		this.BlockRequirements = 
		this. = 
		this.MapZoneId = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData
	System.Boolean Equals(ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData other)

		if (constant7 == constant8)
		      = this.

		    if ( == constant7)
		        System.Nullable`1<System.Int32> dependencyBlockerIndex = this.DependencyBlockerIndex

		        if (other.DependencyBlockerIndex == dependencyBlockerIndex)
		            System.Boolean has_value = this.BlockReasonEntity.has_value

		            if ( == has_value)
		                System.Nullable`1<Unity.Entities.Entity> blockReasonEntity = other.BlockReasonEntity

		                [instruction error - managed method being called is null]
		                return has_value
		            endif
                    
		            ulong local7 = 0
		            return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData
	System.String ToString()
		System.Object[] local1 = new System.Object[5]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184676E03
            endif
		endif
        
		local1[0] = local1
		System.Nullable`1<System.Int32> dependencyBlockerIndex = this.DependencyBlockerIndex

		if (dependencyBlockerIndex == 0)
            goto INSN_184676CAA
        endif

		if (dependencyBlockerIndex == 0)
            goto INSN_184676E23
        endif

		INSN_184676CAA:
		local1[1] = dependencyBlockerIndex
		System.Boolean has_value = this.BlockReasonEntity.has_value

		if (has_value == False)
            goto INSN_184676D06
        endif

		if (has_value == False)
            goto INSN_184676E43
        endif

		INSN_184676D06:
		local1[2] = has_value
		System.Nullable`1<ProjectM.Tiles.PlacementTypeData> blockRequirements = this.BlockRequirements
		  = this.

		if (has_value == False)
            goto INSN_184676D6D
        endif

		if (has_value == False)
            goto INSN_184676E63
        endif

		INSN_184676D6D:
		local1[3] = has_value
		System.Nullable`1<ProjectM.Terrain.MapZoneId> mapZoneId = this.MapZoneId

		if (has_value == False)
            goto INSN_184676DC0
        endif

		if (has_value == False)
            goto INSN_184676E83
        endif

		INSN_184676DC0:
		local1[4] = has_value

		System.String string = System.String.Format("BlockReason={0}
        DependencyBlockerIndex={1}
        BlockReasonEntity={2}
        BlockRequirements={3}
        MapZoneId={4}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_184676E03:

		INSN_184676E23:

		INSN_184676E43:

		INSN_184676E63:

		INSN_184676E83:


