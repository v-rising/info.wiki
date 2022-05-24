Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleBuilding.TerritoryTile& territoryTile, ProjectM.CastleBuilding.CastleFloor& castleFloor)

		if (constant4 == 0)
		    Unity.Entities.Entity sideMeshEntity = territoryTile.SideMeshEntity

		    System.Boolean boolean = .HasComponent(sideMeshEntity) //(Entity entity)

		    if (boolean == False)
		    endif
            

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
                goto INSN_18496BD90
            endif
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_1& displayClass)
		this.unhiddenFloorsDetected = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_1& displayClass)
		displayClass.unhiddenFloorsDetected = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer componentSystem, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateTerritoryRelationToLocalPlayer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.DisableRendering> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Rendering.DisableRendering>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DisableRendering_0 = constant10
		this._ComponentDataFromEntity_DisableRendering_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.CastleBuilding.RunWithoutJobSystem_000001A5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


