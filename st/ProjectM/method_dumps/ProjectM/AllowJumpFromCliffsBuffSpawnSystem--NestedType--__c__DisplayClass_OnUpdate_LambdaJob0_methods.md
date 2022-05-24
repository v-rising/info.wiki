Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AllowJumpFromCliffsBuff& allowJumpFromCliffsBuff, ProjectM.Buff& buff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = this.Item

		    T item2 = this.Item
		      = .
		      = .
		    System.Int32 modificationPriority = allowJumpFromCliffsBuff.ModificationPriority

		    ProjectM.ModificationId modificationId = this.ApplyModification()
		    allowJumpFromCliffsBuff.AllowJumpModificationId = modificationId

		    ProjectM.ModificationId modificationId2 = this.ApplyModification()
		    allowJumpFromCliffsBuff.BlockJumpModificationId = modificationId2

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AllowJumpFromCliffsBuffSpawnSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getJumpFromCliffs = constant1
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		this.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AllowJumpFromCliffsBuffSpawnSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getJumpFromCliffs = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AllowJumpFromCliffsBuffSpawnSystem componentSystem, ProjectM.AllowJumpFromCliffsBuffSpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AllowJumpFromCliffsBuffSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000A65$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AllowJumpFromCliffsBuffSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


