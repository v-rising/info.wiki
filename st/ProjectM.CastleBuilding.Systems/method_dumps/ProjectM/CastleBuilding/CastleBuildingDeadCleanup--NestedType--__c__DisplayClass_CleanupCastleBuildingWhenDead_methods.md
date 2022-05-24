Type: <>c__DisplayClass_CleanupCastleBuildingWhenDead


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Tiles.TileModel& tileModel, ProjectM.Dead& dead)
		System.Int64 local4 = 0x2000
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 0xD70
		ulong local8 = 0
		System.Int64 local9 = 160
		ulong local10 = 0
		ulong local11 = 0

		[instruction error - managed method being called is null]
		System.Int64 local14 = 4

		ProjectM.CastleBuilding.Placement.GetPlacementResult/DeadOperation local15 = ProjectM.CastleBuilding.Placement.GetPlacementResult/DeadOperation.Create()
		ulong local16 = 0

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData local18 = .CreateGetPlacementJobData()
		System.Int64 local19 = 0xD70
		ulong local20 = 0

		ProjectM.CastleBuilding.Placement.PlacementResult local21 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetDeadResult()
		ulong local22 = 0
		ulong local23 = 0
		System.Boolean local24 = local21.UserTeam.has_value
		  = local21.
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> local25 = local21.TileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> local26 = local21.TileModelsToMove
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> local27 = local21.TileModelsToBlock
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> local28 = local21.BlockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> local29 = local21.TileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local30 = local21.TileModelsToAttach
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local31 = local21.TileModelsToDetach

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local32 = .CreateApplyPlacementJobData()
		System.Int32 7 = 7
		  = local32.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingDeadCleanup/<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingDeadCleanup/<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_1849673E7
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.Tiles.TileModel tileModel = .For(local5) //(Int32 i)

		ProjectM.Dead dead = .For(local5) //(Int32 i)

		this.OriginalLambdaBody()
		local5 += 1

		INSN_1849673E7:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingDeadCleanup componentSystem, ProjectM.CastleBuilding.CastleBuildingDeadCleanup/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleBuildingDeadCleanup componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead/ProjectM.CastleBuilding.RunWithoutJobSystem_000000CD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead <>c__DisplayClass_CleanupCastleBuildingWhenDead = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead>()
		return


