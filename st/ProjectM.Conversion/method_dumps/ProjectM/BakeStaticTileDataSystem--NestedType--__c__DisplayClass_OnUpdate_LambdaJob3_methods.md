Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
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
		boolean2 -= constant20
		boolean2 -= constant20

		System.Boolean boolean3 = .HasComponent()

		ProjectM.BoundsMinMax boundsMinMax = .Offset()
		entityInQueryIndex += entityInQueryIndex
		Unity.Collections.NativeArray`1<ProjectM.BoundsMinMax> bounds = this.bounds
		bounds.m_Buffer = constant23

		ProjectM.TileBlob value3 = entityInQueryIndex.Value
		ProjectM.Tiles.TileModelLayerEnum layer = value3.Layer
		layer += entityInQueryIndex

		ProjectM.TileBlob value4 = layer.Value

		Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> orCacheTileDatas = ProjectM.BakeStaticTileDataSystem.GetOrCacheTileDatas<ProjectM.PathfindingTileData>()
		local10 += entityInQueryIndex
		Unity.Collections.NativeArray`1<ProjectM.Tiles.BakedPathfindingTileData> bakedData = this.bakedData
		bakedData.m_Buffer = constant22
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_4& displayClass)
		this.bounds = constant1
		this. = 0
		Unity.Collections.NativeArray`1<ProjectM.SortData> sortDatas = displayClass.sortDatas
		this.sortDatas = sortDatas
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.PathfindingTileData>>> blobCache = displayClass.blobCache
		this.blobCache = blobCache
		Unity.Collections.NativeArray`1<ProjectM.Tiles.BakedPathfindingTileData> bakedData = displayClass.bakedData
		this.bakedData = bakedData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void WriteToDisplayClass(ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_4& displayClass)
		  = this.
		Unity.Collections.NativeArray`1<ProjectM.BoundsMinMax> bounds = this.bounds
		displayClass.CS$<>8__locals4.terrainChunkTilePosition.TileRotation = 
		displayClass.bounds = bounds
		Unity.Collections.NativeArray`1<ProjectM.SortData> sortDatas = this.sortDatas
		displayClass.sortDatas = sortDatas
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.PathfindingTileData>>> blobCache = this.blobCache
		displayClass.blobCache = blobCache
		Unity.Collections.NativeArray`1<ProjectM.Tiles.BakedPathfindingTileData> bakedData = this.bakedData
		displayClass.bakedData = bakedData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TileData> runtime_tileData = runtimes.runtime_tileData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.BakeStaticTileDataSystem componentSystem, ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_4& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BakeStaticTileDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_4& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/ProjectM.RunWithoutJobSystem_00000044$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


