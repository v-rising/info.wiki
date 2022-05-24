Type: <>c__DisplayClass_OnUpdate_LambdaJob13


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.DisableAggroBuff& disableAggroBuff)
		ulong local4 = 0
		ulong local5 = 0

		if (constant12 != 1)

		    System.Boolean boolean = this.HasComponent()

		    if (boolean != False)

		        T item = .Item
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ProjectM.ModificationId modificationId = .ApplyModification()

		        this.set_Item()
		    endif
            

		    if (constant32 == 2)
                goto INSN_18075B8EF
            endif

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_18075B8EF
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .
		    ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		    ulong local25 = 0

		    ProjectM.ModificationId modificationId2 = .ApplyModification()

		    .set_Item()

		    INSN_18075B8EF:

		    .AddComponent<ProjectM.DisableAggroBuffModifications>(entity, local25) //(Entity e, T component)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void ReadFromDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> getAggroable = displayClass.getAggroable
		Unity.Entities.LookupCache m_Cache = displayClass.getAggroable.m_Cache
		this.getAggroable = getAggroable
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this. = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this.modificationStruct.ModificationReferences = modificationReferences
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = modificationReferences
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAggroConsumer.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> getAggroConsumer = displayClass.getAggroConsumer
		this.getAggroConsumer = getAggroConsumer
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.getAggroConsumer.m_Cache = m_Cache2
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void WriteToDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getAggroable = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.getAggroable.m_Cache = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = modificationReferences
		Unity.Entities.LookupCache m_Cache = this.getAggroConsumer.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> getAggroConsumer = this.getAggroConsumer
		displayClass.getAggroConsumer = getAggroConsumer
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getAggroConsumer.m_Cache = m_Cache
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.DisableAggroBuff disableAggroBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	System.Void ScheduleTimeInitialize(ProjectM.Apply_BuffModificationsSystem_Server componentSystem, ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Apply_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13/ProjectM.RunWithoutJobSystem_00000944$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13 <>c__DisplayClass_OnUpdate_LambdaJob13 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13>()
		return


