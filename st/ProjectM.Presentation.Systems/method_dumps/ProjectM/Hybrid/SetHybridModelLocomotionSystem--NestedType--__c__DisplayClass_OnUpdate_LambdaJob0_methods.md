Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelLocomotionComponent locomotionComponent, ProjectM.Hybrid.HybridModelLocomotionData& locomotionData)
		ulong local3 = 0
		System.Single velocity = locomotionData.Velocity

		if (locomotionComponent.UnitLocomotionSupport == local3)

		    System.Single single = UnityEngine.Mathf.Max(velocity, 0.5) //(Single a, Single b)
		else

		    System.Single single2 = UnityEngine.Mathf.Max(velocity, 0.5) //(Single a, Single b)
		    UnityEngine.Animator animator = locomotionComponent.Animator
		    System.Int32 floatBaseLayerAnimScaleSpeed = ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatBaseLayerAnimScaleSpeed

		    animator.SetFloat(floatBaseLayerAnimScaleSpeed, 1) //(Int32 id, Single value)
		endif
        

		System.Boolean isNaN = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN != False)
            goto INSN_180A861BC
        endif

		if (single2 <= 0.10000000149011612)
            goto INSN_180A861BF
        endif

		INSN_180A861BC:

		INSN_180A861BF:
		ProjectM.QuadrupedSecondaryAnimationHandler quadrupedSecondaryAnimationHandler = locomotionComponent.QuadrupedSecondaryAnimationHandler
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(quadrupedSecondaryAnimationHandler, local15) //(Object x, Object y)

		if (boolean == False)
            goto INSN_180A8624E
        endif
		  = locomotionData.
		  = locomotionData.
		ProjectM.QuadrupedSecondaryAnimationHandler quadrupedSecondaryAnimationHandler2 = locomotionComponent.QuadrupedSecondaryAnimationHandler
		quadrupedSecondaryAnimationHandler2._AimTargetWorldPos.z = boolean

		INSN_180A8624E:
		UnityEngine.Animator animator2 = locomotionComponent.Animator
		System.Int32 floatBaseLayerAnimSpeed = ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatBaseLayerAnimSpeed

		animator2.SetFloat(floatBaseLayerAnimSpeed, single2) //(Int32 id, Single value)
		UnityEngine.Animator animator3 = locomotionComponent.Animator
		System.Single velocity2 = locomotionData.Velocity
		System.Int32 floatVelocity = ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatVelocity

		animator3.SetFloat(floatVelocity, velocity2) //(Int32 id, Single value)

		if (locomotionComponent.InCombatSupport == False)
            goto INSN_180A8631B
        endif
		UnityEngine.Animator animator4 = locomotionComponent.Animator
		System.Boolean isInCombat = locomotionData.IsInCombat
		System.Int32 boolIsInCombat = ProjectM.Hybrid.SetHybridModelLocomotionSystem.BoolIsInCombat

		animator4.SetBool(boolIsInCombat, isInCombat) //(Int32 id, Boolean value)

		INSN_180A8631B:

		if (locomotionData.AdditiveTurnSupport == False)
            goto INSN_180A8636C
        endif
		UnityEngine.Animator animator5 = locomotionComponent.Animator
		System.Single additiveTurn = locomotionData.AdditiveTurn
		System.Int32 floatAdditiveTurn = ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatAdditiveTurn

		animator5.SetFloat(floatAdditiveTurn, additiveTurn) //(Int32 id, Single value)

		INSN_180A8636C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelLocomotionComponent hybridModelLocomotionComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelLocomotionData hybridModelLocomotionData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelLocomotionComponent, hybridModelLocomotionData) //(HybridModelLocomotionComponent locomotionComponent, HybridModelLocomotionData& locomotionData)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.SetHybridModelLocomotionSystem componentSystem)
		ulong local2 = 0

		this.ScheduleTimeInitialize(componentSystem, local2) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


