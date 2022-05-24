Type: <>c__DisplayClass_OnUpdate_LambdaJob13


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.DisableAggroBuff& disableAggroBuff, ProjectM.DisableAggroBuffModifications& modifications)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    T item = .Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean = .RemoveModification()

		    this.set_Item()
		endif
        

		[instruction error - managed method being called is null]

		if (local5 != 0)
            goto INSN_18052A888
        endif

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		System.Boolean boolean2 = .RemoveModification()

		.set_Item()

		INSN_18052A888:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void ReadFromDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> getAggroable = displayClass.getAggroable
		Unity.Entities.LookupCache m_Cache = displayClass.getAggroable.m_Cache
		this.getAggroable = getAggroable
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this. = m_Cache
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAggroConsumer.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> getAggroConsumer = displayClass.getAggroConsumer
		this.getAggroConsumer = getAggroConsumer
		this.getAggroConsumer.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void WriteToDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getAggroable = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.getAggroable.m_Cache = 
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAggroConsumer.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> getAggroConsumer = this.getAggroConsumer
		displayClass.getAggroConsumer = getAggroConsumer
		displayClass.getAggroConsumer.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.DisableAggroBuff> runtime_disableAggroBuff = runtimes.runtime_disableAggroBuff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.DisableAggroBuff disableAggroBuff = .For(local5) //(Int32 i)

		    ProjectM.DisableAggroBuffModifications disableAggroBuffModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_BuffModificationsSystem_Server componentSystem, ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/ProjectM.RunWithoutJobSystem_00000A49$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13 <>c__DisplayClass_OnUpdate_LambdaJob13 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13>()
		return


