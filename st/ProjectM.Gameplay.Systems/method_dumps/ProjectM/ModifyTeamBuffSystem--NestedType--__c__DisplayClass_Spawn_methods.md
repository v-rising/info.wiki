Type: <>c__DisplayClass_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& entityOwner, ProjectM.Buff& buff, ProjectM.ModifyTeamBuff& modifyTeamBuff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		    ulong local7 = 0
		      = .

		    if ( == local7)

		        System.Boolean boolean2 = this.HasComponent()

		        if (boolean2 != False)

		            T item2 = this.Item
		              = .
		        endif
                

		        Unity.Entities.DynamicBuffer`1<T> item3 = this.Item

		        [instruction error - managed method being called is null]
		        ulong local14 = 0
		        ulong local15 = 0
		        System.Int32 m_InternalCapacity = item3.m_InternalCapacity

		        ProjectM.ModificationId modificationId = .ApplyModification()
		        System.Int32 local19 = modificationId.Id

		        this.set_Item()

		        .AddComponent<ProjectM.ModifyTeamBuffModification>(entity, local15) //(Entity e, T component)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ReadFromDisplayClass(ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getTeam = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.NetworkedEntityModificationBuffer> getTeamModifications = displayClass.getTeamModifications
		this. = 
		  = displayClass.
		this.getTeamModifications = getTeamModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void WriteToDisplayClass(ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getTeam = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.NetworkedEntityModificationBuffer> getTeamModifications = this.getTeamModifications
		displayClass. = 
		  = this.
		displayClass.getTeamModifications = getTeamModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ModifyTeamBuff modifyTeamBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ScheduleTimeInitialize(ProjectM.ModifyTeamBuffSystem componentSystem, ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyTeamBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn/ProjectM.RunWithoutJobSystem_0000043D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn <>c__DisplayClass_Spawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn>()
		return


