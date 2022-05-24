Type: <>c__DisplayClass_Evaluation


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void OriginalLambdaBody(ProjectM.Behaviours.EvaluateCastOptionsRequest& request)

		if (request.Destroy == False)

		    ProjectM.AbilityBar_Shared componentData = .GetComponentData<ProjectM.AbilityBar_Shared>()

		    System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean != False)
		        ProjectM.Behaviours.EvaluateCastOptionsRequestStatus status = request.Status

		        if (status == 0)

		            ProjectM.Behaviours.EvaluateCastOptionsSystem.FindCandidate()
		            return
		        endif
                

		        if (status != 1)
                    goto INSN_180607906
                endif

		        ProjectM.Behaviours.EvaluateCastOptionsSystem.SuccessDelay()
		        return
		    endif
            
		    request.Status = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void WriteToDisplayClass(ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Behaviours.EvaluateCastOptionsRequest evaluateCastOptionsRequest = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.EvaluateCastOptionsSystem componentSystem, ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation/ProjectM.Behaviours.RunWithoutJobSystem_000005D3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation <>c__DisplayClass_Evaluation = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation>()
		return


