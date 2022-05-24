Type: <>c__DisplayClass_OnUpdate_LambdaJob7


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.SetDynamicCollisionHardnessBuff& hardnessBuff, ProjectM.SetDynamicCollisionHardnessModifications& modifications)

		if (constant2 == 0)
		endif
        

		T item = this.Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if ( == 0)
            goto INSN_181990254
        endif

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Boolean boolean = .RemoveModification()

		INSN_181990254:

		if ( == 0)
            goto INSN_181990290
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Boolean boolean2 = .RemoveModification()

		INSN_181990290:

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ReadFromDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = displayClass.getDynamicCollision
		Unity.Entities.LookupCache m_Cache = displayClass.getDynamicCollision.m_Cache
		this.getDynamicCollision = getDynamicCollision
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this. = m_Cache
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void WriteToDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getDynamicCollision = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass.getDynamicCollision.m_Cache = 
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SetDynamicCollisionHardnessBuff> runtime_hardnessBuff = runtimes.runtime_hardnessBuff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SetDynamicCollisionHardnessBuff setDynamicCollisionHardnessBuff = .For(local5) //(Int32 i)

		    ProjectM.SetDynamicCollisionHardnessModifications setDynamicCollisionHardnessModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_BuffModificationsSystem_Server componentSystem, ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7/ProjectM.RunWithoutJobSystem_00000A13$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7 <>c__DisplayClass_OnUpdate_LambdaJob7 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>()
		return


