Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity teamEntity, ProjectM.CastleBuilding.CastleTeam& castleTeam, ProjectM.CastleBuilding.CastleAreaConnection& castleAreaConnection)
		ulong local4 = 0
		  = castleAreaConnection.

		System.Boolean isValid = .IsValid()

		if (isValid != False)

		    .AddComponent<ProjectM.CastleBuilding.CastleAreasTeamsSystem/HandledEvent>(teamEntity) //(Entity e)

		    System.Boolean boolean = .ContainsKey(teamEntity) //(TKey key)

		    if (boolean != False)
                goto INSN_184700DB8
            endif

		    .Add(teamEntity, teamEntity) //(TKey key, TValue item)

		    if (this.debugLog == False)
                goto INSN_184700DB8
            endif

		    System.String string = System.String.Format("Update lookup map for castle area team connection - castleArea: {0}, teamEntity: {1}", boolean, boolean) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		else

		    if (constant30 != 0)

		        System.Boolean boolean2 = .TryGetSyncedEntity(local4) //(Entity& entity)

		        if (boolean2 == False)
                    goto INSN_184700DB8
                endif
		    endif
            

		    System.String string2 = System.String.Format("Invalid CastleArea in CastleAreaConnection for CastleTeam {0}", local12) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleAreasTeamsSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.isClient = constant1
		System.Boolean debugLog = displayClass.debugLog
		this.commandBuffer = commandBuffer
		this.debugLog = debugLog
		Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea = displayClass.teamsFromCastleArea
		this.teamsFromCastleArea = teamsFromCastleArea
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleAreasTeamsSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.isClient = constant1
		System.Boolean debugLog = this.debugLog
		displayClass.commandBuffer = commandBuffer
		displayClass.debugLog = debugLog
		Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea = this.teamsFromCastleArea
		displayClass.teamsFromCastleArea = teamsFromCastleArea
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleTeam castleTeam = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleAreaConnection castleAreaConnection = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleAreasTeamsSystem componentSystem, ProjectM.CastleBuilding.CastleAreasTeamsSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleAreasTeamsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_00002668$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


