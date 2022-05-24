Type: <>c__DisplayClass_ClaimPylonJob


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UserOwner& tileModelUserOwner, ProjectM.CastleBuilding.CastleHeartConnection& heartConnection)
		  = heartConnection.

		[instruction error - managed method being called is null]

		if (NetworkedEntity == 0)

		    [instruction error - managed method being called is null]
		    tileModelUserOwner. = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void ReadFromDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_1& displayClass)
		this.targetStation = constant1
		ProjectM.ControlledBy characterUserOwner = displayClass.characterUserOwner
		this.characterUserOwner = characterUserOwner
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void WriteToDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_1& displayClass)
		displayClass.targetStation = constant1
		ProjectM.ControlledBy characterUserOwner = this.characterUserOwner
		displayClass.characterUserOwner = characterUserOwner
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UserOwner userOwner = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleHeartConnection castleHeartConnection = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	System.Void ScheduleTimeInitialize(ProjectM.PylonstationSystem componentSystem, ProjectM.PylonstationSystem/<>c__DisplayClass8_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PylonstationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob/ProjectM.RunWithoutJobSystem_00000C5D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob <>c__DisplayClass_ClaimPylonJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob>()
		return


