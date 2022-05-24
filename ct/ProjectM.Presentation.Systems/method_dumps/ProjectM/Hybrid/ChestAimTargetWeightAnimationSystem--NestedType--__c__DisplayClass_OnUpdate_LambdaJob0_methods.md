Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelAnimationComponent animationComponent, ProjectM.Hybrid.AnimatorLastState& state)

		ProjectM.VampireSecondaryAnimationHandler componentInChildren = animationComponent.GetComponentInChildren<ProjectM.VampireSecondaryAnimationHandler>()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInChildren, local5) //(Object x, Object y)

		if (boolean != False)
		    System.Single blendIn = state.BlendIn
		    ulong local8 = 0
		    System.Single chestAimWeight = componentInChildren.ChestAimWeight

		    if (blendIn > local8)

		        System.Single single = UnityEngine.Mathf.Clamp01()
		    else
		    endif
            
		    ulong local12 = 0

		    if (state.UseChestAimIk != local12)
                goto INSN_1821F6112
            endif

		    System.Single single2 = UnityEngine.Mathf.Min(chestAimWeight, 1) //(Single a, Single b)

		    INSN_1821F6112:
		    single2 = chestAimWeight

		    System.Single single3 = UnityEngine.Mathf.Max(single2, single2) //(Single a, Single b)

		    if (state.HasState != False)
                goto INSN_1821F6162
            endif
		    System.Single startTime = state.StartTime

		    if (state.HasState != False)
                goto INSN_1821F6162
            endif
		    System.Single local18 = local16 / 0.1
		    ulong local19 = 0
		    startTime = single3

		    System.Single single4 = UnityEngine.Mathf.MoveTowards(startTime, local19, local18) //(Single current, Single target, Single maxDelta)
		    single3 = single4

		    INSN_1821F6162:
		    componentInChildren.ChestAimWeight = single3
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/<>c__DisplayClass0_0& displayClass)
		this.time = constant1
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.time = constant1
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelAnimationComponent hybridModelAnimationComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.AnimatorLastState animatorLastState = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelAnimationComponent, animatorLastState) //(HybridModelAnimationComponent animationComponent, AnimatorLastState& state)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem componentSystem, ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChestAimTargetWeightAnimationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.ChestAimTargetWeightAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


