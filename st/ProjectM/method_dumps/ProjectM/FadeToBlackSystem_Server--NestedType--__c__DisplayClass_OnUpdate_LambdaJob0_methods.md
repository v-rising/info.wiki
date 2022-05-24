Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.FadeToBlack& fadeToBlack, ProjectM.FadeToBlack_Manual& manual)

		if (constant1 == 2)
		    manual.NormalizedValue = constant3
		    EntityCommandBufferSafe commandBuffer = this.commandBuffer
		    ulong local6 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local6) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.FadeToBlackSystem_Server/<>c__DisplayClass1_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.deltaTime = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.FadeToBlackSystem_Server/<>c__DisplayClass1_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.deltaTime = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.FadeToBlack fadeToBlack = .For(local5) //(Int32 i)

		    ProjectM.FadeToBlack_Manual fadeToBlack_Manual = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.FadeToBlackSystem_Server componentSystem, ProjectM.FadeToBlackSystem_Server/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FadeToBlackSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000139A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FadeToBlackSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


