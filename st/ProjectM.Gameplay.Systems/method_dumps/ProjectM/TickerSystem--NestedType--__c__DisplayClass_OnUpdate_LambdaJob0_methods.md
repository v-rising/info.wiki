Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Ticker& ticker, ProjectM.PrefabGUID& prefabGUID)
		System.Single timeToNextTick = ticker.TimeToNextTick
		ulong local5 = 0
		ulong local6 = 0
		ticker.TimeToNextTick = timeToNextTick
		ticker.TimeToNextTick = constant5

		.Add()

		if (local6 < ticker.TimeToNextTick)
		    System.Int32 maxTicks = ticker.MaxTicks

		    if (ticker.TicksMade != maxTicks)
                goto INSN_18071AB80
            endif
		    Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		    ulong local11 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local11) //(EntityCommandBuffer commandBuffer, Entity entity, DestroyDebugReason debugReason)

		    INSN_18071AB80:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TickerSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.TickerSystem/CallFunction> functionsToCallList = displayClass.functionsToCallList
		this.deltaTime = constant1
		this.functionsToCallList = functionsToCallList
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TickerSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.TickerSystem/CallFunction> functionsToCallList = this.functionsToCallList
		displayClass.deltaTime = constant1
		displayClass.functionsToCallList = functionsToCallList
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Ticker ticker = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TickerSystem componentSystem, ProjectM.TickerSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TickerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000E85$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TickerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


