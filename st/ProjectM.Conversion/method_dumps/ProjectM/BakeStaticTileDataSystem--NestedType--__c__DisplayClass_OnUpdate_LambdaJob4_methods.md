Type: <>c__DisplayClass_OnUpdate_LambdaJob4


	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.TileData& tileData, Unity.Transforms.LocalToWorld& localToWorld)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local9 = item.GuidHash

		    ..ctor(local9) //(T value)
		else
		    ulong local10 = 0
		endif
        

		ProjectM.TileBlob value = .Value

		ProjectM.TileBlob value2 = .Value

		System.Boolean boolean2 = .HasComponent()
		  = boolean2.
		boolean2 -= constant22
		boolean2 -= constant22

		System.Boolean boolean3 = .HasComponent()

		ProjectM.BoundsMinMax boundsMinMax = .Offset()

		System.Int32 int32 = .Add()

		ProjectM.TileBlob value3 = .Value

		Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> orCacheTileDatas = ProjectM.BakeStaticTileDataSystem.GetOrCacheTileDatas<ProjectM.SurfaceFluffData>()

		System.Int32 int322 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ReadFromDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_5& displayClass)
		this.bakedBounds = constant1
		this. = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.SurfaceFluffData>>> blobCache = displayClass.blobCache
		this.blobCache = blobCache
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedSurfaceFluffData> bakedTiles = displayClass.bakedTiles
		this.bakedTiles = bakedTiles
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void WriteToDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_5& displayClass)
		  = this.
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedSurfaceFluffDataBounds> bakedBounds = this.bakedBounds
		displayClass.CS$<>8__locals5.terrainChunkTilePosition.TileRotation = 
		displayClass.bakedBounds = bakedBounds
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.SurfaceFluffData>>> blobCache = this.blobCache
		displayClass.blobCache = blobCache
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedSurfaceFluffData> bakedTiles = this.bakedTiles
		displayClass.bakedTiles = bakedTiles
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TileData> runtime_tileData = runtimes.runtime_tileData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    System.Int32 int32 = .For(local5) //(Int32 i)

		    ProjectM.TileData tileData = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ScheduleTimeInitialize(ProjectM.BakeStaticTileDataSystem componentSystem, ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_5& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BakeStaticTileDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_5& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/ProjectM.RunWithoutJobSystem_0000004D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4 <>c__DisplayClass_OnUpdate_LambdaJob4 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		return


