Type: <>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void OriginalLambdaBody(Unity.Entities.Entity progressionEntity, Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement>& unlockedProgresionElements)

		ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void ReadFromDisplayClass(ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)
		ProjectM.Shared.UserContentFlags userContentFlags = displayClass.userContentFlags
		this.userContentFlags = userContentFlags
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

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void WriteToDisplayClass(ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)
		displayClass.userContentFlags = constant1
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

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	System.Void ScheduleTimeInitialize(ProjectM.UpdateUnlockedProgressionOnDeserialize componentSystem, ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateUnlockedProgressionOnDeserialize componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged/ProjectM.RunWithoutJobSystem_00000F64$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged <>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged>()
		return


