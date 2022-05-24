Type: <>c__DisplayClass_Destroy


	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification& modification)
		ulong local3 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean2 = .RemoveModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ReadFromDisplayClass(ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		this.getHealth = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this. = 
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void WriteToDisplayClass(ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.getHealth = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass. = 
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification maxHealthBuffModification = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ScheduleTimeInitialize(ProjectM.MaxHealthBuffSystem componentSystem, ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MaxHealthBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy/ProjectM.RunWithoutJobSystem_0000042B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy <>c__DisplayClass_Destroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy>()
		return


