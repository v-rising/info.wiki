Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Server/ClanModifiedEvent& clanModifiedEvent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_0& displayClass)
		this.clanModified = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_0& displayClass)
		displayClass.clanModified = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Server/ClanModifiedEvent clanModifiedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer componentSystem, ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateTerritoryRelationToLocalPlayer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


