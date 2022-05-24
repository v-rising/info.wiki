Type: <>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)

		System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()
		    ProjectM.Shared.UserContentFlags userContent = user.UserContent
		    System.Int32 local9 = userContent.value__

		    ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void ReadFromDisplayClass(ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)
		this.entityManager = constant1
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		this.jobData = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void WriteToDisplayClass(ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)
		displayClass.entityManager = constant1
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		displayClass.jobData = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	System.Void ScheduleTimeInitialize(ProjectM.UpdateUnlockedProgressionOnDeserialize componentSystem, ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateUnlockedProgressionOnDeserialize componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged/ProjectM.RunWithoutJobSystem_00000F5B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged <>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged>()
		return


