Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TileData& tileData, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local5 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local8 = item.GuidHash

		    ..ctor(local8) //(T value)
		endif
        

		System.Int32 length = this.Length

		ProjectM.TileBlob value = .Value

		ProjectM.TileBlob value2 = .Value

		System.Boolean boolean2 = .HasComponent()
		ProjectM.TilePosition terrainChunkTilePosition = this.terrainChunkTilePosition
		  = boolean2.
		boolean2 -= terrainChunkTilePosition
		boolean2 -= terrainChunkTilePosition

		System.Boolean boolean3 = terrainChunkTilePosition.HasComponent()

		ProjectM.BoundsMinMax boundsMinMax = terrainChunkTilePosition.Offset()

		this.Add()

		ProjectM.TileBlob value3 = this.Value

		.Add()

		ProjectM.TileBlob value4 = .Value

		Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> orCacheTileDatas = ProjectM.BakeStaticTileDataSystem.GetOrCacheTileDatas<ProjectM.CollisionData>()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_1& displayClass)
		this.bounds = constant1
		Unity.Collections.NativeList`1<ProjectM.SortData> sortDatas = displayClass.sortDatas
		this.sortDatas = sortDatas
		this.terrainChunkTilePosition.TileRotation = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.CollisionData>>> blobCache = displayClass.blobCache
		this.blobCache = blobCache
		Unity.Collections.NativeList`1<ProjectM.Tiles.BakedCollisionTiles> bakedData = displayClass.bakedData
		this.bakedData = bakedData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_1& displayClass)
		ProjectM.Tiles.TileRotation tileRotation = this.terrainChunkTilePosition.TileRotation
		displayClass.bounds = constant1
		Unity.Collections.NativeList`1<ProjectM.SortData> sortDatas = this.sortDatas
		displayClass.CS$<>8__locals1.terrainChunkTilePosition.TileRotation = tileRotation
		displayClass.sortDatas = sortDatas
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.CollisionData>>> blobCache = this.blobCache
		displayClass.blobCache = blobCache
		Unity.Collections.NativeList`1<ProjectM.Tiles.BakedCollisionTiles> bakedData = this.bakedData
		displayClass.bakedData = bakedData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TileData tileData = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BakeStaticTileDataSystem componentSystem, ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BakeStaticTileDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000029$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


