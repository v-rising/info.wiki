Type: <>c__DisplayClass_OnUpdate_LambdaJob21


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.ModifyAggroRangesBuffModifications& modifications)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item

		    if (constant15 != 0)

		        Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		        System.Boolean boolean2 = this.RemoveModification()
		    endif
            
		    ProjectM.ModificationId aggroConeRadiusModId = modifications.AggroConeRadiusModId

		    if (aggroConeRadiusModId == 0)
                goto INSN_18052DBD9
            endif

		    Unity.Entities.DynamicBuffer`1<T> item3 = this.Item
		    System.Int32 local13 = aggroConeRadiusModId.Id

		    System.Boolean boolean3 = this.RemoveModification()

		    INSN_18052DBD9:

		    this.set_Item()
		endif
        

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_18052DCDD
        endif

		T item4 = .Item
		ProjectM.ModificationId alertCircleRadiusModId = modifications.AlertCircleRadiusModId

		if (alertCircleRadiusModId == 0)
            goto INSN_18052DC7C
        endif

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		System.Int32 local20 = alertCircleRadiusModId.Id

		System.Boolean boolean5 = .RemoveModification()

		INSN_18052DC7C:
		ProjectM.ModificationId alertConeRadiusModId = modifications.AlertConeRadiusModId

		if (alertConeRadiusModId == 0)
            goto INSN_18052DCB4
        endif

		Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		System.Int32 local25 = alertConeRadiusModId.Id

		System.Boolean boolean6 = .RemoveModification()

		INSN_18052DCB4:

		.set_Item()

		INSN_18052DCDD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void ReadFromDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroModifiers> getAggroModifiers = displayClass.getAggroModifiers
		Unity.Entities.LookupCache m_Cache = displayClass.getAggroModifiers.m_Cache
		this.getAggroModifiers = getAggroModifiers
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this. = m_Cache
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAlertModifiers.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers> getAlertModifiers = displayClass.getAlertModifiers
		this.getAlertModifiers = getAlertModifiers
		this.getAlertModifiers.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void WriteToDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getAggroModifiers = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass.getAggroModifiers.m_Cache = 
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAlertModifiers.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers> getAlertModifiers = this.getAlertModifiers
		displayClass.getAlertModifiers = getAlertModifiers
		displayClass.getAlertModifiers.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ModifyAggroRangesBuffModifications modifyAggroRangesBuffModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_BuffModificationsSystem_Server componentSystem, ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21/ProjectM.RunWithoutJobSystem_00000A91$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21 <>c__DisplayClass_OnUpdate_LambdaJob21 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21>()
		return


