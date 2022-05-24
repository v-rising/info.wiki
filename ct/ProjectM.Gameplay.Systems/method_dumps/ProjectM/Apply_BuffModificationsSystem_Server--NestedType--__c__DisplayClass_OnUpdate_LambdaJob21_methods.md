Type: <>c__DisplayClass_OnUpdate_LambdaJob21


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.ModifyAggroRangesBuff& modifyAggroFactorsBuff)
		ulong local4 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item

		    T item2 = .Item
		    ulong local8 = 0

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        ProjectM.ModificationId modificationId = .ApplyModification()
		    endif
            

		    if (boolean == False)
                goto INSN_181CE080A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		    ProjectM.ModificationId modificationId2 = .ApplyModification()

		    INSN_181CE080A:

		    if (boolean == False)
                goto INSN_181CE0884
            endif

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		    local16 = local24

		    ProjectM.ModificationId modificationId3 = .ApplyModification()

		    INSN_181CE0884:

		    if (boolean == False)
                goto INSN_181CE0907
            endif

		    Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		    local16 = local32

		    ProjectM.ModificationId modificationId4 = .ApplyModification()

		    INSN_181CE0907:

		    this.set_Item()

		    .set_Item()
		endif
        

		.AddComponent<ProjectM.ModifyAggroRangesBuffModifications>(entity, local4) //(Entity e, T component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void ReadFromDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroModifiers> getAggroModifiers = displayClass.getAggroModifiers
		Unity.Entities.LookupCache m_Cache = displayClass.getAggroModifiers.m_Cache
		this.getAggroModifiers = getAggroModifiers
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers> getAlertModifiers = displayClass.getAlertModifiers
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAlertModifiers.m_Cache
		this.getAlertModifiers = getAlertModifiers
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.getAlertModifiers.m_Cache = m_Cache2
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this.modificationStruct.ModificationReferences = modificationReferences
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = modificationReferences
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void WriteToDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getAggroModifiers = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers> getAlertModifiers = this.getAlertModifiers
		displayClass.getAggroModifiers.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getAlertModifiers.m_Cache
		displayClass.getAlertModifiers = getAlertModifiers
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.getAlertModifiers.m_Cache = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = modificationReferences
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ModifyAggroRangesBuff modifyAggroRangesBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void ScheduleTimeInitialize(ProjectM.Apply_BuffModificationsSystem_Server componentSystem, ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Apply_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/ProjectM.RunWithoutJobSystem_0000098C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21 <>c__DisplayClass_OnUpdate_LambdaJob21 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21>()
		return


