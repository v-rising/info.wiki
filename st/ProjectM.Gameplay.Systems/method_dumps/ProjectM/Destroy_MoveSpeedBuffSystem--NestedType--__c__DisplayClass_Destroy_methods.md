Type: <>c__DisplayClass_Destroy


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyMovementSpeedBuffModification& modification)
		System.Int32 120 = 120

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean2 = .RemoveModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ReadFromDisplayClass(ProjectM.Destroy_MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = displayClass.getSpeedModifications
		this. = 
		  = displayClass.
		this.getSpeedModifications = getSpeedModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void WriteToDisplayClass(ProjectM.Destroy_MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = this.getSpeedModifications
		displayClass. = 
		  = this.
		displayClass.getSpeedModifications = getSpeedModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyMovementSpeedBuffModification modifyMovementSpeedBuffModification = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_MoveSpeedBuffSystem componentSystem, ProjectM.Destroy_MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_MoveSpeedBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy/ProjectM.RunWithoutJobSystem_00000483$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy <>c__DisplayClass_Destroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Destroy>()
		return


