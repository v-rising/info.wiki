Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.TileData& tileData, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local6 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local9 = item.GuidHash

		    ..ctor(local9) //(T value)
		else
		endif
        

		ProjectM.TileBlob value = .Value
		System.Single single = value.PivotSettings.CustomPivotPoint.y

		ProjectM.TileBlob value2 = .Value

		System.Boolean boolean2 = .HasComponent()
		  = boolean2.
		boolean2 -= constant24
		boolean2 -= constant24

		System.Boolean boolean3 = .HasComponent()

		ProjectM.BoundsMinMax boundsMinMax = .Offset()

		System.Int32 int32 = .Add()

		ProjectM.PrefabGUID value3 = .Value
		System.Int32 local21 = value3.GuidHash

		ProjectM.TileBlob value4 = .Value

		Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>> orCacheTileDatas2dArray = ProjectM.BakeStaticTileDataSystem.GetOrCacheTileDatas2dArray<ProjectM.PlacementData>()

		System.Int32 int322 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_3& displayClass)
		this.bakedBounds = constant1
		this. = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>>> blobCache = displayClass.blobCache
		this.blobCache = blobCache
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedPlacementTiles> bakedTiles = displayClass.bakedTiles
		this.bakedTiles = bakedTiles
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_3& displayClass)
		  = this.
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedPlacementTilesBounds> bakedBounds = this.bakedBounds
		displayClass.CS$<>8__locals3.terrainChunkTilePosition.TileRotation = 
		displayClass.bakedBounds = bakedBounds
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>>> blobCache = this.blobCache
		displayClass.blobCache = blobCache
		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedPlacementTiles> bakedTiles = this.bakedTiles
		displayClass.bakedTiles = bakedTiles
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TileData> runtime_tileData = runtimes.runtime_tileData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.BakeStaticTileDataSystem componentSystem, ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_3& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BakeStaticTileDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_3& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_0000003B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


