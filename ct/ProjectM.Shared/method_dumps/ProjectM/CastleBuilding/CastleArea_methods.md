Type: CastleArea


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	System.Boolean IsValid()

		if (constant1 == 0)

		    System.Boolean boolean = .TryGetSyncedEntity()

		    if (boolean == False)
		        return boolean
		    endif
            
		    ulong local4 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local4, local1) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]
		    return cultureData
		endif
        
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	static System.Boolean op_Equality(ProjectM.CastleBuilding.CastleArea a, ProjectM.CastleBuilding.CastleArea b)
		System.Byte castleAreaIndex = b.CastleAreaIndex

		System.Boolean boolean = a.Equals()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	static System.Boolean op_Inequality(ProjectM.CastleBuilding.CastleArea a, ProjectM.CastleBuilding.CastleArea b)
		System.Byte castleAreaIndex = b.CastleAreaIndex

		System.Boolean boolean = a.Equals()
		System.Boolean local6 = boolean == False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	System.Int32 GetHashCode()

		System.Int32 hashCode = .GetHashCode()

		[instruction error - managed method being called is null]

		System.Int32 hashCode2 = .GetHashCode()
		System.Int64 local6 = constant3 * 31
		local6 += hashCode
		System.Int64 local7 = local6 * 31
		hashCode2 += local7
		return hashCode2



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		        local5 = obj

		        System.Boolean boolean = this.Equals()
		        return boolean
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	System.Boolean Equals(ProjectM.CastleBuilding.CastleArea other)
		ulong local2 = 0

		if (constant2 == constant1)
		    ProjectM.Terrain.ChunkSceneType sceneType = this.ChunkId.SceneType

		    [instruction error - managed method being called is null]

		    if (sceneType != constant6)
		        System.Byte castleAreaIndex = other.CastleAreaIndex

		        if (this.CastleAreaIndex == castleAreaIndex)

		            System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		            System.Boolean boolean2 = .TryGetSyncedEntity(local2) //(Entity& entity)

		            if (boolean == boolean2)

		                System.Boolean boolean3 = Unity.Entities.ComponentType.op_Equality(local2, local2) //(ComponentType lhs, ComponentType rhs)
		                return boolean3
		            endif
                    
		            ulong local13 = 0
		            return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	System.String ToString()

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)

		    System.String string = .ToString()

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat(string, " ", string2) //(String str0, String str1, String str2)
		else
		endif
        
		System.Object[] local10 = new System.Object[4]

		if (local10 == 0)
            goto INSN_1827BA583
        endif

		if (local10 == 0)
            goto INSN_1827BA6A5
        endif

		INSN_1827BA583:
		local10[0] = local10
		ProjectM.Terrain.ChunkSceneType sceneType = this.ChunkId.SceneType

		if (sceneType == constant30)
            goto INSN_1827BA5DF
        endif

		if (sceneType == constant32)
            goto INSN_1827BA6C5
        endif

		INSN_1827BA5DF:
		local10[1] = sceneType
		System.Byte castleAreaIndex = this.CastleAreaIndex

		if (castleAreaIndex == constant37)
            goto INSN_1827BA631
        endif

		if (castleAreaIndex == constant39)
            goto INSN_1827BA6E5
        endif

		INSN_1827BA631:
		local10[2] = castleAreaIndex

		if ("NOT SYNCED" == 0)
            goto INSN_1827BA667
        endif

		if (castleAreaIndex == constant44)
            goto INSN_1827BA705
        endif

		INSN_1827BA667:
		local10[3] = "NOT SYNCED"

		System.String string4 = System.String.Format("[FromChunk={0}, TerrainChunk={1}, CastleAreaIndex={2}, CastleAreaParentTileModel={3}]", local10) //(String format, Object[] args)
		return string4
		throw new System.NullReferenceException()

		INSN_1827BA6A5:

		INSN_1827BA6C5:

		INSN_1827BA6E5:

		INSN_1827BA705:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleArea
	static System.Boolean TryGetTeamForCastleArea(ProjectM.CastleBuilding.CastleArea& castleArea, Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> teamFromEntity, Unity.Entities.Entity& castleTeamEntity)
		ulong local4 = 0

		if (constant6 == local4)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean = teamFromEntity.HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean == False)
		        ulong local8 = 0

		        [instruction error - managed method being called is null]
		        castleTeamEntity.Index = boolean
		    else

		        T item = .Item

		        System.Boolean boolean2 = .TryGetSyncedEntity(castleTeamEntity) //(Entity& entity)
		    else
		        System.Byte castleAreaIndex = castleArea.CastleAreaIndex

		        System.Boolean boolean3 = teamsFromCastleArea.TryGetValue()
		    endif
            
		    return boolean3


