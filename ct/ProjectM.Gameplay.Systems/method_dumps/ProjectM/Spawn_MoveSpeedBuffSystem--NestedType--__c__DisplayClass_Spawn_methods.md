Type: <>c__DisplayClass_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.ModifyMovementSpeedBuff& moveSpeedBuff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local8 = 0
		    System.Boolean local9 = moveSpeedBuff.MultiplyAdd != local8

		    if (moveSpeedBuff.Curve != local8)
		    endif
            

		    ProjectM.ModificationId modificationId = .ApplyModification()
		    System.Int32 local16 = modificationId.Id

		    this.set_Item()

		    .AddComponent<ProjectM.ModifyMovementSpeedBuffModification>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ReadFromDisplayClass(ProjectM.Spawn_MoveSpeedBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = displayClass.getSpeedModifications
		this. = 
		  = displayClass.
		this.getSpeedModifications = getSpeedModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void WriteToDisplayClass(ProjectM.Spawn_MoveSpeedBuffSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = this.getSpeedModifications
		displayClass. = 
		  = this.
		displayClass.getSpeedModifications = getSpeedModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ModifyMovementSpeedBuff modifyMovementSpeedBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ScheduleTimeInitialize(ProjectM.Spawn_MoveSpeedBuffSystem componentSystem, ProjectM.Spawn_MoveSpeedBuffSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Spawn_MoveSpeedBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn/ProjectM.RunWithoutJobSystem_00000465$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn <>c__DisplayClass_Spawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Spawn_MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Spawn>()
		return


