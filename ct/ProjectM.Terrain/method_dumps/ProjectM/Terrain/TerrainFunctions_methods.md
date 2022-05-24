Type: TerrainFunctions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static Unity.Mathematics.float3 GetBlockWorldPosition(System.UInt32 x, System.UInt32 y, System.UInt32 blockTileSize)
		ulong local3 = 0

		System.Single single = ProjectM.Tiles.SpaceConversion.TileToLocal(local3) //(Single value)
		System.Single local6 = single * 0.5
		x. = single
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static Unity.Mathematics.float3 GetBlockWorldPosition(System.UInt32 x, System.UInt32 y, System.UInt32 blockTileSize, System.Single heightOffset)
		ulong local4 = 0

		System.Single single = ProjectM.Tiles.SpaceConversion.TileToLocal(local4) //(Single value)
		heightOffset = single
		System.Single local8 = heightOffset * 0.5
		x. = 0
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static Unity.Mathematics.quaternion GetBlockWorldRotation(System.Int32 meshRotationOffset)
		System.Single local1 =  * 0.017453292
		System.Single local2 = local1 * 0.5
		ulong local5 = 0
		meshRotationOffset.m_value = local5
		return meshRotationOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static System.Void BindOngoingModifications(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity terrainEntity, Unity.Entities.Entity targetEntity)

		System.Boolean boolean = .HasComponent<ProjectM.Terrain.OngoingModification>(terrainEntity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification> dynamicBuffer = .AddBuffer<ProjectM.Terrain.OngoingModification>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification> buffer = .GetBuffer<ProjectM.Terrain.OngoingModification>()
		ulong local7 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182A2D87C
        endif

		ProjectM.Terrain.OngoingModification item = .Item

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_182A2D890
        endif
		local7 += 1

		System.Int32 length2 = .Length

		INSN_182A2D87C:

		System.Int32 int32 = .Add(targetEntity) //(T elem)

		INSN_182A2D890:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static System.Void BindOngoingModifications(Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification>& buffer, Unity.Entities.Entity targetEntity)
		ulong local2 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    ProjectM.Terrain.OngoingModification item = buffer.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_182A2D94A
            endif
		    local2 += 1

		    System.Int32 length2 = buffer.Length
		endif
        

		System.Int32 int32 = buffer.Add(targetEntity) //(T elem)

		INSN_182A2D94A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static System.Void RemoveOngoingModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity terrainEntity, Unity.Entities.Entity targetEntity)

		System.Boolean boolean = .HasComponent<ProjectM.Terrain.OngoingModification>(terrainEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification> buffer = .GetBuffer<ProjectM.Terrain.OngoingModification>()
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.Terrain.OngoingModification item = .Item

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            .RemoveAt(local6) //(Int32 index)
		        endif
                
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static System.Void RemoveOngoingModification(Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification>& modifications, Unity.Entities.Entity targetEntity)
		ulong local2 = 0

		System.Int32 length = modifications.Length

		if (length > 0)

		    ProjectM.Terrain.OngoingModification item = modifications.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)

		        modifications.RemoveAt(local2) //(Int32 index)
		    endif
            
		    local2 += 1

		    System.Int32 length2 = modifications.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	static System.Void SetDirty(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity terrain)

		System.Boolean boolean = .HasComponent<ProjectM.Terrain.DirtyTerrain>(terrain) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.DirtyTerrain>(terrain) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainFunctions
	System.Void .ctor()

		base..ctor()
		return


