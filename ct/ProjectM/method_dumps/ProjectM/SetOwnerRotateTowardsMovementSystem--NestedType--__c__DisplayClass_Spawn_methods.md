Type: <>c__DisplayClass_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.SetOwnerRotateTowardsMovement& rotateTowardsMouse)
		System.Int32 80 = 80

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = this.Item
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    ProjectM.ModificationId modificationId = .ApplyModification()
		    System.Int32 local18 = modificationId.Id

		    this.set_Item()

		    .AddComponent<ProjectM.SetOwnerRotateTowardsMovementSystem/Modification>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ReadFromDisplayClass(ProjectM.SetOwnerRotateTowardsMovementSystem/<>c__DisplayClass3_0& displayClass)
		  = displayClass.
		this.getTargetDirection = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getModifications = displayClass.getModifications
		this. = 
		  = displayClass.
		this.getModifications = getModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void WriteToDisplayClass(ProjectM.SetOwnerRotateTowardsMovementSystem/<>c__DisplayClass3_0& displayClass)
		  = this.
		displayClass.getTargetDirection = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getModifications = this.getModifications
		displayClass. = 
		  = this.
		displayClass.getModifications = getModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SetOwnerRotateTowardsMovement setOwnerRotateTowardsMovement = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ScheduleTimeInitialize(ProjectM.SetOwnerRotateTowardsMovementSystem componentSystem, ProjectM.SetOwnerRotateTowardsMovementSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetOwnerRotateTowardsMovementSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn/ProjectM.RunWithoutJobSystem_00001413$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn <>c__DisplayClass_Spawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn>()
		return


