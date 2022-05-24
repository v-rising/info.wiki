Type: SurfaceFluffAllowanceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.CalculateDirtyFluffChunksSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.CalculateDirtyFluffChunksSystem>()
		this._CalculateDirtyFluffSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.SurfaceFluffAllowance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunk>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._TerrainChunksQuery = constant22
		Unity.Entities.EntityQueryDesc[] local8 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local9[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileSurfaceFluffTag>()
		local9[1] = componentType4

		Unity.Entities.EntityQueryDesc entityQueryDesc = ProjectM.TileModelQueryDesc.QueryEnabledTileModels(local9) //(ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_181115580
            endif
		endif
        
		local8[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._SurfaceFluffTileModelDataQuery = constant40
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArrayAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.Terrain.CalculateDirtyFluffChunksSystem _CalculateDirtyFluffSystem = this._CalculateDirtyFluffSystem

		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds> eventsAsync = .GetEventsAsync()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunk> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.TerrainChunk>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Tiles.BakedSurfaceFluffData> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Tiles.BakedSurfaceFluffData>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Tiles.BakedSurfaceFluffDataBounds> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Tiles.BakedSurfaceFluffDataBounds>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.SurfaceFluffAllowance> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Terrain.SurfaceFluffAllowance>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.TileData>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.TilePosition>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.TileBounds>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle5 = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()
		Unity.Entities.EntityQuery _TerrainChunksQuery = this._TerrainChunksQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.SurfaceFluffAllowanceSystem/UpdateSurfaceFluffAllowance>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = .Dispose()

		base.set_Dependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem
	static System.Void WriteSurfaceFluffAllowance(ProjectM.TilePosition tilePosition, ProjectM.Tiles.TileDatas`1<ProjectM.SurfaceFluffData>& surfaceFluffTiles, ProjectM.BoundsMinMax bounds, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance> fluffAllowance)
		ulong local5 = 0

		if ( > local5)
		    ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation

		    ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.SurfaceFluffData> item = surfaceFluffTiles.Item
		    T data = item.Data

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		     += int2
		    int2 += constant5

		    System.Boolean boolean = bounds.Contains()

		    if (boolean != False)
		         -= chunkTileOffset
		        local12 -= chunkTileOffset

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        System.Int32 local17 = chunkTileOffset.x
		        local17.m_value = local12
		    endif
            
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


