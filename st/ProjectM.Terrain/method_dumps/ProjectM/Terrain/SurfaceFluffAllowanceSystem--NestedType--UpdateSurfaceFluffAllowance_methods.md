Type: UpdateSurfaceFluffAllowance


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem/UpdateSurfaceFluffAllowance
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk> nativeArray = .GetNativeArray<ProjectM.Terrain.TerrainChunk>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Tiles.BakedSurfaceFluffData> getBakedSurfaceFluffData = this.GetBakedSurfaceFluffData

		System.Boolean boolean = chunk.Has<ProjectM.Tiles.BakedSurfaceFluffData>(getBakedSurfaceFluffData) //(BufferTypeHandle`1 chunkBufferTypeHandle)

		if (boolean != False)
		    Unity.Entities.BufferTypeHandle`1<ProjectM.Tiles.BakedSurfaceFluffData> getBakedSurfaceFluffData2 = this.GetBakedSurfaceFluffData

		    Unity.Entities.BufferAccessor`1<ProjectM.Tiles.BakedSurfaceFluffData> bufferAccessor = chunk.GetBufferAccessor<ProjectM.Tiles.BakedSurfaceFluffData>()
		    Unity.Entities.BufferTypeHandle`1<ProjectM.Tiles.BakedSurfaceFluffDataBounds> getBakedSurfaceFluffDataBounds = this.GetBakedSurfaceFluffDataBounds

		    Unity.Entities.BufferAccessor`1<ProjectM.Tiles.BakedSurfaceFluffDataBounds> bufferAccessor2 = chunk.GetBufferAccessor<ProjectM.Tiles.BakedSurfaceFluffDataBounds>()
		else
		endif
        
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.SurfaceFluffAllowance> surfaceFluffAllowanceType = this.SurfaceFluffAllowanceType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.SurfaceFluffAllowance> bufferAccessor3 = chunk.GetBufferAccessor<ProjectM.Terrain.SurfaceFluffAllowance>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> getLocalToWorld = this.GetLocalToWorld

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = chunk.GetNativeArray<Unity.Transforms.LocalToWorld>()
		ulong local20 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_1810923DD
        endif

		System.Boolean boolean2 = .ContainsKey()

		if (boolean2 == False)
            goto INSN_18109239D
        endif
		ulong local24 = 0
		  = .
		  = .
		  = .

		System.Boolean boolean3 = .ContainsKey()
		  = boolean3.

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		this.UpdateFluffAllowance()

		INSN_18109239D:
		local20 += 1

		System.Int32 count2 = chunk.Count

		INSN_1810923DD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem/UpdateSurfaceFluffAllowance
	System.Void UpdateFluffAllowance(System.Int32 terrainChunkIndex, ProjectM.Terrain.TerrainChunk terrainChunk, ProjectM.TilePosition terrainChunkTile, ProjectM.Terrain.SurfaceFluffAllowanceSystem/BakedDataAccessors bakedDataAccessors, Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance> fluffAllowance)
		ulong local6 = 0
		System.Int32 80 = 80
		ulong local7 = 0

		Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local8 = .GetValuesForKey()
		ulong local9 = 0
		  = local8.


