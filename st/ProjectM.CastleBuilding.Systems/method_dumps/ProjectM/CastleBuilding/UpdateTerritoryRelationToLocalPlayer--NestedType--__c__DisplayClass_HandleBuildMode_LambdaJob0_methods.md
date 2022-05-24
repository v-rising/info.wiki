Type: <>c__DisplayClass_HandleBuildMode_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleBuilding.TerritoryTile& territoryTile, ProjectM.CastleBuilding.CastleFloor& castleFloor)
		ulong local5 = 0

		Unity.Entities.Entity neighbourFloor = castleFloor.GetNeighbourFloor(local5) //(CardinalDirection direction)
		ulong local7 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local10 = 1
		System.UInt32 local12 = local10 + 1

		Unity.Entities.Entity neighbourFloor2 = castleFloor.GetNeighbourFloor()
		ulong local14 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		Unity.Entities.Entity neighbourFloor3 = castleFloor.GetNeighbourFloor()
		ulong local19 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		Unity.Entities.Entity neighbourFloor4 = castleFloor.GetNeighbourFloor()
		ulong local24 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		this.Add()
		Unity.Entities.Entity sideMeshEntity = territoryTile.SideMeshEntity
		neighbourFloor4 += local10
		neighbourFloor4 += local10

		if (neighbourFloor4 == 0)

		    System.Boolean boolean = .HasComponent(sideMeshEntity) //(Entity entity)

		    if (boolean != False)
                goto INSN_184967884
            endif
		    System.Int64 local30 = 2

		    System.Boolean boolean2 = .HasComponent()

		    .Add()

		    .Add()
		    return
		endif
        

		System.Boolean boolean3 = .HasComponent(sideMeshEntity) //(Entity entity)

		if (boolean3 == False)

		    INSN_184967884:
		    System.Int64 local33 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass12_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile> entitiesToSetMeshFor = displayClass.entitiesToSetMeshFor
		this.entitiesToSetMeshFor = entitiesToSetMeshFor
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSetSide = displayClass.disableRenderingActionToSetSide
		this.disableRenderingActionToSetSide = disableRenderingActionToSetSide
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSetFloor = displayClass.disableRenderingActionToSetFloor
		this.disableRenderingActionToSetFloor = disableRenderingActionToSetFloor
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass12_0& displayClass)
		displayClass.entitiesToSetMeshFor = constant1
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSetSide = this.disableRenderingActionToSetSide
		displayClass.disableRenderingActionToSetSide = disableRenderingActionToSetSide
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSetFloor = this.disableRenderingActionToSetFloor
		displayClass.disableRenderingActionToSetFloor = disableRenderingActionToSetFloor
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.TerritoryTile territoryTile = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleFloor castleFloor = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer componentSystem, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateTerritoryRelationToLocalPlayer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.DisableRendering> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Rendering.DisableRendering>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DisableRendering_0 = constant10
		this._ComponentDataFromEntity_DisableRendering_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_000001AE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0 <>c__DisplayClass_HandleBuildMode_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0>()
		return


