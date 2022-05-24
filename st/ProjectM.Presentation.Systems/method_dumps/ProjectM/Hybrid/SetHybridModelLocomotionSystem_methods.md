Type: SetHybridModelLocomotionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		System.Boolean isReadOnly = base.IsReadOnly
		ulong local5 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(local5, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Animator.StringToHash("float_baseLayerAnimScaleSpeed") //(String name)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatBaseLayerAnimScaleSpeed = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_baseLayerAnimSpeed") //(String name)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatBaseLayerAnimSpeed = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("float_velocity") //(String name)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatVelocity = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("bool_isInCombat") //(String name)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem.BoolIsInCombat = int324

		System.Int32 int325 = UnityEngine.Animator.StringToHash("float_additiveTurn") //(String name)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem.FloatAdditiveTurn = int325
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelLocomotionComponent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelLocomotionData>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant37
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.SetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant43' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelLocomotionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelLocomotionComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelLocomotionData>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


