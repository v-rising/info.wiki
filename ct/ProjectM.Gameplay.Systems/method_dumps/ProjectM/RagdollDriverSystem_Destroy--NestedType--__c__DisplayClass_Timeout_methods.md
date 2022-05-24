Type: <>c__DisplayClass_Timeout


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RagdollDriver& ragdollDriver)
		System.Single spawnTime = ragdollDriver.SpawnTime

		if (constant1 > spawnTime)
		    EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		    ulong local6 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(destroyCommandBuffer, entity, local6) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void ReadFromDisplayClass(ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)
		System.Single time = displayClass.time
		this.time = time
		this.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void WriteToDisplayClass(ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.time = constant1
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RagdollDriver ragdollDriver = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	System.Void ScheduleTimeInitialize(ProjectM.RagdollDriverSystem_Destroy componentSystem, ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RagdollDriverSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout/ProjectM.RunWithoutJobSystem_00000CB6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout <>c__DisplayClass_Timeout = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout>()
		return


