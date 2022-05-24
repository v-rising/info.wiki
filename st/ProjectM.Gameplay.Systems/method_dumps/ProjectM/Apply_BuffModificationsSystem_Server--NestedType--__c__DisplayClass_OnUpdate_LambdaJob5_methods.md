Type: <>c__DisplayClass_OnUpdate_LambdaJob5


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		    ProjectM.ModificationId modificationId = .ApplyModification()
		    System.Int32 local16 = modificationId.Id

		    this.set_Item()
		endif
        

		.AddComponent<ProjectM.FlyOnlyMapCollisionModifications>(entity, local4) //(Entity e, T component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ReadFromDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> getMapCollision = displayClass.getMapCollision
		Unity.Entities.LookupCache m_Cache = displayClass.getMapCollision.m_Cache
		this.getMapCollision = getMapCollision
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this. = m_Cache
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void WriteToDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getMapCollision = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.getMapCollision.m_Cache = 
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ScheduleTimeInitialize(ProjectM.Apply_BuffModificationsSystem_Server componentSystem, ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Apply_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/ProjectM.RunWithoutJobSystem_000008FC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5 <>c__DisplayClass_OnUpdate_LambdaJob5 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		return


