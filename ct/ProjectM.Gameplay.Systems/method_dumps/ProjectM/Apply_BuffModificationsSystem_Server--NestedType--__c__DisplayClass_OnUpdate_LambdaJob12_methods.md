Type: <>c__DisplayClass_OnUpdate_LambdaJob12


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.EntityOwner& entityOwner)
		ulong local5 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		    ProjectM.ModificationId modificationId = .ApplyModification()

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    ProjectM.ModificationId modificationId2 = .ApplyModification()

		    this.set_Item()
		endif
        

		.AddComponent<ProjectM.FollowBuffOwnerModifications>(entity, local5) //(Entity e, T component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void ReadFromDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> getFollower = displayClass.getFollower
		Unity.Entities.LookupCache m_Cache = displayClass.getFollower.m_Cache
		this.getFollower = getFollower
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this. = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> getEntityModifications = displayClass.getEntityModifications
		this.modificationStruct.ModificationReferences = modificationReferences
		  = displayClass.
		this.getEntityModifications = getEntityModifications
		this. = modificationReferences
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getIntModifications = displayClass.getIntModifications
		this.getIntModifications = getIntModifications
		this. = modificationReferences
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void WriteToDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getFollower = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.getFollower.m_Cache = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> getEntityModifications = this.getEntityModifications
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		  = this.
		displayClass.getEntityModifications = getEntityModifications
		displayClass. = modificationReferences
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getIntModifications = this.getIntModifications
		displayClass.getIntModifications = getIntModifications
		displayClass. = modificationReferences
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_181CDCDD7
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.Buff buff = .For(local5) //(Int32 i)

		ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		local5 += 1

		INSN_181CDCDD7:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	System.Void ScheduleTimeInitialize(ProjectM.Apply_BuffModificationsSystem_Server componentSystem, ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Apply_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12/ProjectM.RunWithoutJobSystem_0000093B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12 <>c__DisplayClass_OnUpdate_LambdaJob12 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12>()
		return


