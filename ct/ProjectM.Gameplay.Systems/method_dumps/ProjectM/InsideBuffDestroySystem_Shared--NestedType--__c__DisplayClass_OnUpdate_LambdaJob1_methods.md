Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HasResidentBuff& hasResident, ProjectM.Buff& buff)

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean != False)
		    Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		    ulong local8 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local8) //(EntityCommandBuffer commandBuffer, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.InsideBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> toDestroy = displayClass.toDestroy
		this.toDestroy = toDestroy
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.InsideBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)
		displayClass.toDestroy = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.HasResidentBuff hasResidentBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.InsideBuffDestroySystem_Shared componentSystem, ProjectM.InsideBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InsideBuffDestroySystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_0000080B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InsideBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


