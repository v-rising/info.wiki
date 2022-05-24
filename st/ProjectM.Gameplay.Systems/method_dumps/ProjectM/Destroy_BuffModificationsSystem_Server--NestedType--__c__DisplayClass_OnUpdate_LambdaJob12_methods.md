Type: <>c__DisplayClass_OnUpdate_LambdaJob12


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.FollowBuffOwnerModifications& modifications)
		ulong local4 = 0

		if (constant8 != local4)

		    T item = .Item
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean = .RemoveModification()
		    ProjectM.ModificationId followModeModId = modifications.FollowModeModId

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		    System.Int32 local12 = followModeModId.Id

		    System.Boolean boolean2 = .RemoveModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void ReadFromDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> getFollower = displayClass.getFollower
		Unity.Entities.LookupCache m_Cache = displayClass.getFollower.m_Cache
		this.getFollower = getFollower
		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> getEntityModifications = displayClass.getEntityModifications
		this. = m_Cache
		  = displayClass.
		this.getEntityModifications = getEntityModifications
		this. = m_Cache
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getIntModifications = displayClass.getIntModifications
		this.getIntModifications = getIntModifications
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void WriteToDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getFollower = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> getEntityModifications = this.getEntityModifications
		displayClass.getFollower.m_Cache = 
		  = this.
		displayClass.getEntityModifications = getEntityModifications
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getIntModifications = this.getIntModifications
		displayClass.getIntModifications = getIntModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.FollowBuffOwnerModifications followBuffOwnerModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_BuffModificationsSystem_Server componentSystem, ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/ProjectM.RunWithoutJobSystem_00000A40$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12 <>c__DisplayClass_OnUpdate_LambdaJob12 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12>()
		return


