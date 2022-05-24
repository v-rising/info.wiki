Type: <>c__DisplayClass_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.MaxHealthBuff& maxHealthBuff)

		T item = .Item
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local7 = 0
		Unity.Entities.BufferHeader* local8 = item2.m_Buffer

		if (constant14 <= local7)

		    if (constant14 == local7)
                goto INSN_1806640D4
            endif
		else
		endif
        
		ulong local11 = 0

		ProjectM.ModificationId modificationId = local11.ApplyModification()
		System.Int32 local16 = modificationId.Id

		INSN_1806640D4:

		this.set_Item()

		.AddComponent<ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ReadFromDisplayClass(ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		this.getHealth = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this. = 
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void WriteToDisplayClass(ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.getHealth = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass. = 
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes runtimes = base.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.MaxHealthBuff maxHealthBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ScheduleTimeInitialize(ProjectM.MaxHealthBuffSystem componentSystem, ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MaxHealthBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn/ProjectM.RunWithoutJobSystem_00000422$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn <>c__DisplayClass_Spawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn>()
		return


