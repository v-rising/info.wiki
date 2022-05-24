Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Pathfinding.PathRequest& pathRequest)

		if (pathRequest.Status != 2)
		    System.Int32 handledFrame = pathRequest.HandledFrame
		    handledFrame += 20

		    if (constant2 > handledFrame)
		        pathRequest.Destroy = True
		    endif
            

		    if (pathRequest.Destroy == False)
                goto INSN_1852CAB7A
            endif

		    .DestroyEntity(entity) //(Entity e)
		    return

		    INSN_1852CAB7A:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Pathfinding.PathRequestDestroySystem/<>c__DisplayClass4_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.frame = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Pathfinding.PathRequestDestroySystem/<>c__DisplayClass4_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.frame = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Pathfinding.PathRequest pathRequest = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Pathfinding.PathRequestDestroySystem componentSystem, ProjectM.Pathfinding.PathRequestDestroySystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Pathfinding.RunWithoutJobSystem_00000043$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


