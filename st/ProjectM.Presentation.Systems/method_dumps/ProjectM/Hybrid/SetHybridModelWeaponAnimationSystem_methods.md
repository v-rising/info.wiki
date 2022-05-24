Type: SetHybridModelWeaponAnimationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(SetHybridModelWeaponAnimationSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(local5, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Animator.StringToHash("int_weaponType") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.INTWeaponType = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_unarmedLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatUnarmedLocomotionCycleOffset = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("float_spearLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSpearLocomotionCycleOffset = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("float_swordLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSwordLocomotionCycleOffset = int324

		System.Int32 int325 = UnityEngine.Animator.StringToHash("float_scytheLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatScytheLocomotionCycleOffset = int325

		System.Int32 int326 = UnityEngine.Animator.StringToHash("float_crossbowLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatCrossbowLocomotionCycleOffset = int326

		System.Int32 int327 = UnityEngine.Animator.StringToHash("float_maceLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatMaceLocomotionCycleOffset = int327

		System.Int32 int328 = UnityEngine.Animator.StringToHash("float_slasherLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSlasherLocomotionCycleOffset = int328

		System.Int32 int329 = UnityEngine.Animator.StringToHash("float_axeLocomotionCycleOffset") //(String name)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatAxeLocomotionCycleOffset = int329
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelWeaponAnimationComponent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCurrentEquipment>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant40
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant46' (constant value of type System.UInt16)}, local13, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelWeaponAnimationComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCurrentEquipment>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


