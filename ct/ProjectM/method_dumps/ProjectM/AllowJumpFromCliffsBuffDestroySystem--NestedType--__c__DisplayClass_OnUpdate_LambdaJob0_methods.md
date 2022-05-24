Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AllowJumpFromCliffsBuff& allowJumpFromCliffsBuff, ProjectM.Buff& buff)

		if (constant2 == 0)
		endif
        

		System.Boolean boolean = this.HasComponent()

		if (boolean == False)
            goto INSN_181B61AEF
        endif

		Unity.Entities.DynamicBuffer`1<T> item = this.Item

		T item2 = this.Item
		  = .
		  = .

		System.Boolean boolean2 = this.RemoveModification()

		System.Boolean boolean3 = this.RemoveModification()

		this.set_Item()

		INSN_181B61AEF:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AllowJumpFromCliffsBuffDestroySystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getJumpFromCliffs = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AllowJumpFromCliffsBuffDestroySystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getJumpFromCliffs = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AllowJumpFromCliffsBuff allowJumpFromCliffsBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AllowJumpFromCliffsBuffDestroySystem componentSystem, ProjectM.AllowJumpFromCliffsBuffDestroySystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AllowJumpFromCliffsBuffDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000A74$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AllowJumpFromCliffsBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


