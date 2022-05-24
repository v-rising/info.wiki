Type: <>c__DisplayClass_Cleanup


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Behaviours.EvaluateCastOptionsRequest& request)

		System.Boolean boolean = this.HasComponent<ProjectM.Dead>()

		if (boolean == False)

		    System.Boolean boolean2 = this.HasComponent<Unity.Transforms.Translation>()

		    if (boolean2 != False)
                goto INSN_18060706C
            endif
		endif
        
		request.Destroy = True

		INSN_18060706C:

		System.Boolean boolean3 = this.HasComponent<Unity.Entities.Disabled>()

		if (boolean3 == False)
            goto INSN_180607086
        endif
		request.Destroy = True

		INSN_180607086:

		if (request.Status != 2)
            goto INSN_18060709B
        endif
		System.Int32 successFrame = request.SuccessFrame
		successFrame += 100

		if (this.frame <= successFrame)
            goto INSN_18060709B
        endif
		request.Destroy = True

		INSN_18060709B:

		if (request.Destroy == False)
            goto INSN_1806070B0
        endif

		.DestroyEntity(entity) //(Entity e)

		INSN_1806070B0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.entityManager = constant1
		System.Int32 frame = displayClass.frame
		this.frame = frame
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void WriteToDisplayClass(ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.entityManager = constant1
		System.Int32 frame = this.frame
		displayClass.frame = frame
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.EvaluateCastOptionsRequest evaluateCastOptionsRequest = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.EvaluateCastOptionsSystem componentSystem, ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup/ProjectM.Behaviours.RunWithoutJobSystem_000005CA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup <>c__DisplayClass_Cleanup = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup>()
		return


