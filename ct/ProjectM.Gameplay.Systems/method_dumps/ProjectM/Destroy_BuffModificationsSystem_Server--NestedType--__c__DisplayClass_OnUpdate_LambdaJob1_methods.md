Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.AbilityCastImpairModifications& modifications)

		if (constant1 == 0)
		endif
        

		if (constant8 == 0)
            goto INSN_18198D9C6
        endif

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Boolean boolean = .RemoveModification()

		this.set_Item()

		INSN_18198D9C6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> getAbilityBar_Shared = displayClass.getAbilityBar_Shared
		Unity.Entities.LookupCache m_Cache = displayClass.getAbilityBar_Shared.m_Cache
		this.getAbilityBar_Shared = getAbilityBar_Shared
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this. = m_Cache
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getAbilityBar_Shared = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.getAbilityBar_Shared.m_Cache = 
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.AbilityCastImpairModifications abilityCastImpairModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_BuffModificationsSystem_Server componentSystem, ProjectM.Destroy_BuffModificationsSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000009DD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


