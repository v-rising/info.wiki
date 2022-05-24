Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelLocomotionComponent locomotionComponent, ProjectM.Hybrid.HybridModelStrafeLocomotionData& locomotionStrafeData)
		UnityEngine.Animator animator = locomotionComponent.Animator
		System.Int32 floatSmoothInputX = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatSmoothInputX

		animator.SetFloatID()
		System.Single single = locomotionStrafeData.SmoothInput.y
		System.Int32 floatSmoothInputY = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatSmoothInputY

		animator.SetFloat(floatSmoothInputY, single) //(Int32 id, Single value)
		System.Int32 floatSlowSmoothInputX = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatSlowSmoothInputX

		animator.SetFloatID()
		System.Single single2 = locomotionStrafeData.SlowSmoothInput.y
		System.Int32 floatSlowSmoothInputY = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatSlowSmoothInputY

		animator.SetFloat(floatSlowSmoothInputY, single2) //(Int32 id, Single value)
		System.Int32 floatNoZeroInstantInputX = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatNoZeroInstantInputX

		animator.SetFloatID()
		System.Single single3 = locomotionStrafeData.NoZeroInstantInput.y
		System.Int32 floatNoZeroInstantInputY = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.FloatNoZeroInstantInputY

		animator.SetFloat(floatNoZeroInstantInputY, single3) //(Int32 id, Single value)
		System.Boolean movementKeyPressed = locomotionStrafeData.MovementKeyPressed
		System.Int32 boolMovementKeyPressed = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.BoolMovementKeyPressed

		animator.SetBool(boolMovementKeyPressed, movementKeyPressed) //(Int32 id, Boolean value)
		System.Boolean turn180 = locomotionStrafeData.Turn180
		System.Int32 bool180Turn = ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem.Bool180Turn

		animator.SetBool(bool180Turn, turn180) //(Int32 id, Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelLocomotionComponent hybridModelLocomotionComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelStrafeLocomotionData hybridModelStrafeLocomotionData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelLocomotionComponent, hybridModelStrafeLocomotionData) //(HybridModelLocomotionComponent locomotionComponent, HybridModelStrafeLocomotionData& locomotionStrafeData)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem componentSystem)
		ulong local2 = 0

		this.ScheduleTimeInitialize(componentSystem, local2) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


