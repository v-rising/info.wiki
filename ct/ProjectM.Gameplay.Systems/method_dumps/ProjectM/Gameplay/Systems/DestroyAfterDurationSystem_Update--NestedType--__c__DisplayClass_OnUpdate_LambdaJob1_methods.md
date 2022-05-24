Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DestroyAfterDuration& destroyAfterDuration)
		System.Int32 conditionId = destroyAfterDuration.ConditionId

		System.Boolean boolean = this.CheckConditionGroup(entity, entity, entity, conditionId) //(Entity self, Entity owner, Entity target, Int32 conditionIndex)

		if (boolean != False)

		    if (boolean == False)
		    endif
            
		    EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer

		    ProjectM.Shared.DestroyUtility.DestroyWithReason(destroyCommandBuffer, entity, 1, 10) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyReason reason, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/<>c__DisplayClass8_0& displayClass)
		ProjectM.ServerTime time = displayClass.time
		this.time = time
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/<>c__DisplayClass8_0& displayClass)
		ProjectM.ServerTime time = this.time
		displayClass.time = time
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DestroyAfterDuration destroyAfterDuration = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update componentSystem, ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyAfterDurationSystem_Update componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001159$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.DestroyAfterDurationSystem_Update/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


