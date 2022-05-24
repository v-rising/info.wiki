Type: <>c__DisplayClass_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& entityOwner, ProjectM.Buff& buff, ProjectM.ModifyTeamBuff& modifyTeamBuff, ProjectM.ModifyTeamBuffModification& modification)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		    T item3 = this.Item
		      = .
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    System.Boolean boolean2 = .ModifyModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ReadFromDisplayClass(ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getTeam = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.NetworkedEntityModificationBuffer> getTeamModifications = displayClass.getTeamModifications
		this. = 
		  = displayClass.
		this.getTeamModifications = getTeamModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void WriteToDisplayClass(ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getTeam = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.NetworkedEntityModificationBuffer> getTeamModifications = this.getTeamModifications
		displayClass. = 
		  = this.
		displayClass.getTeamModifications = getTeamModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ModifyTeamBuff modifyTeamBuff = .For(local5) //(Int32 i)

		    ProjectM.ModifyTeamBuffModification modifyTeamBuffModification = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ScheduleTimeInitialize(ProjectM.ModifyTeamBuffSystem componentSystem, ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyTeamBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update/ProjectM.RunWithoutJobSystem_00000446$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update <>c__DisplayClass_Update = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update>()
		return


