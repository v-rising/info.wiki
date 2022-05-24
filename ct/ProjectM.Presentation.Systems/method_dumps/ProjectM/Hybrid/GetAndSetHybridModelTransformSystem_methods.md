Type: GetAndSetHybridModelTransformSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 112 = 112
		ulong local7 = 0
		ulong local9 = 0
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>NonVampires_entityQuery = this.<>NonVampires_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>NonVampires_profilerMarker = this.<>NonVampires_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires>()
		System.Int64 local21 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant46 == 0)

		    if (local21 != 0)
		        System.UInt32 local24 = local21 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires>()
		    local21 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local21 != 0)
                goto INSN_182D5853B
            endif

		    if (local21 == 0)
                goto INSN_182D57C7A
            endif
		    System.UInt32 local35 = local21 - 1

		    INSN_182D57C7A:

		    [instruction error - managed method being called is null]
		    ulong local37 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182D58434
            endif

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.Hybrid.HybridModel componentData = .GetComponentData<ProjectM.Hybrid.HybridModel>()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Mounter componentData2 = .GetComponentData<ProjectM.Mounter>()

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Hybrid.HybridModelUser>()

		    if (boolean == False)
                goto INSN_182D58403
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    ProjectM.Hybrid.HybridModelUser componentData3 = .GetComponentData<ProjectM.Hybrid.HybridModelUser>()

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    ProjectM.Hybrid.HybridMountComponent componentObject = .GetComponentObject<ProjectM.Hybrid.HybridMountComponent>()

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    UnityEngine.Transform componentObject2 = .GetComponentObject<UnityEngine.Transform>(item) //(Entity entity)

		    ProjectM.QuadrupedSecondaryAnimationHandler componentInChildren = componentObject.GetComponentInChildren<ProjectM.QuadrupedSecondaryAnimationHandler>()
		    ulong local61 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(componentInChildren, local61) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182D5813A
            endif

		    System.Boolean boolean3 = .HasComponent<ProjectM.Network.LocalControlled>()

		    if (boolean3 != False)
                goto INSN_182D57ED1
            endif

		    ProjectM.TargetDirection component = .GetComponent<ProjectM.TargetDirection>()
		    System.Single defaultRotationSpeed = component.DefaultRotationSpeed
		      = component.
		    System.Single single = component.ForcedDirection._Value.z

		    INSN_182D57ED1:
		      = component.
		      = component.
		      = component.
		      = component.
		      = component.
		      = component.

		    UnityEngine.Transform transform = componentObject.transform

		    UnityEngine.Vector3 forward = .forward
		    System.Single single2 = forward.z

		    [instruction error - managed method being called is null]
		    System.Single single3 = forward.z

		    System.Single single4 = UnityEngine.Vector3.Angle()

		    UnityEngine.Transform transform2 = componentObject.transform

		    UnityEngine.Vector3 right = .right
		    System.Single single5 = right.z

		    [instruction error - managed method being called is null]
		    System.Single single6 = right.z

		    System.Single posNeg = .GetPosNeg()

		    ProjectM.Velocity component2 = .GetComponent<ProjectM.Velocity>()
		      = component2.

		    [instruction error - managed method being called is null]
		      = component2.

		    componentInChildren.FeedMounterData()

		    INSN_182D5813A:

		    ProjectM.VampireSecondaryAnimationHandler componentInChildren2 = componentObject2.GetComponentInChildren<ProjectM.VampireSecondaryAnimationHandler>()
		    ulong local101 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(componentInChildren2, local101) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_182D58395
            endif

		    ProjectM.Hybrid.HybridModelLocomotionData component3 = .GetComponent<ProjectM.Hybrid.HybridModelLocomotionData>()
		    System.Single single7 = component3.AimDirection.y
		    System.Boolean additiveTurnSupport = component3.AdditiveTurnSupport

		    if (single7 <= componentObject.TrotVelocityThreshold)
                goto INSN_182D581F4
            endif
		    System.Single gallopVelocityThreshold = componentObject.GallopVelocityThreshold

		    if (gallopVelocityThreshold <= single7)
                goto INSN_182D581F4
            endif
		    componentInChildren2.MountMovementPhase = 1

		    INSN_182D581F4:

		    if (single7 > componentObject.GallopVelocityThreshold)
                goto INSN_182D58210
            endif
		    componentInChildren2.MountMovementPhase = 0

		    INSN_182D58210:
		    componentInChildren2.MountMovementPhase = 2

		    UnityEngine.Animator componentInChildren3 = componentObject.GetComponentInChildren<UnityEngine.Animator>()
		    componentInChildren2.MountAnimator = componentInChildren3
		    System.Single riderBendOffsetDuringIdle = componentObject.RiderBendOffsetDuringIdle
		    componentInChildren2.BendOffsetDuringIdle = riderBendOffsetDuringIdle
		    System.Single riderBendOffsetDuringTrot = componentObject.RiderBendOffsetDuringTrot
		    componentInChildren2.BendOffsetDuringTrot = riderBendOffsetDuringTrot
		    System.Single riderBendOffsetDuringGallop = componentObject.RiderBendOffsetDuringGallop
		    componentInChildren2.BendOffsetDuringGallop = riderBendOffsetDuringGallop
		    System.Single riderLeanStrength = componentObject.RiderLeanStrength
		    componentInChildren2.LeanStrength = riderLeanStrength
		    RootMotion.FinalIK.LimbIK leftArmIK = componentInChildren2.LeftArmIK
		    RootMotion.FinalIK.IKSolverLimb solver = leftArmIK.solver
		    UnityEngine.Transform leftHandAttachmentPoint = componentObject.LeftHandAttachmentPoint

		    UnityEngine.Vector3 position = .position
		    System.Single single8 = position.z
		    solver.IKPosition.z = single8
		    RootMotion.FinalIK.LimbIK leftArmIK2 = componentInChildren2.LeftArmIK
		    RootMotion.FinalIK.IKSolverLimb solver2 = leftArmIK2.solver
		    UnityEngine.Transform leftHandAttachmentPoint2 = componentObject.LeftHandAttachmentPoint

		    UnityEngine.Quaternion rotation = .rotation
		    solver2.IKRotation = constant151
		    RootMotion.FinalIK.LimbIK rightArmIK = componentInChildren2.RightArmIK
		    RootMotion.FinalIK.IKSolverLimb solver3 = rightArmIK.solver
		    UnityEngine.Transform rightHandAttachmentPoint = componentObject.RightHandAttachmentPoint

		    UnityEngine.Vector3 position2 = .position
		    System.Single single9 = position2.z
		    solver3.IKPosition.z = single9
		    RootMotion.FinalIK.LimbIK rightArmIK2 = componentInChildren2.RightArmIK
		    RootMotion.FinalIK.IKSolverLimb solver4 = rightArmIK2.solver
		    UnityEngine.Transform rightHandAttachmentPoint2 = componentObject.RightHandAttachmentPoint

		    UnityEngine.Quaternion rotation2 = .rotation
		    solver4.IKRotation = constant160
		    UnityEngine.CapsuleCollider[] mountColliders = componentObject.MountColliders

		    componentInChildren2.UpdateMountColliders(mountColliders) //(CapsuleCollider[] CapsuleColliders)

		    INSN_182D58395:
		    UnityEngine.Transform attachmentPoint = componentObject.AttachmentPoint

		    UnityEngine.Vector3 position3 = .position
		    System.Single single10 = position3.z
		    UnityEngine.Transform attachmentPoint2 = componentObject.AttachmentPoint

		    UnityEngine.Quaternion rotation3 = .rotation

		    componentObject2.SetPositionAndRotation()

		    INSN_182D58403:
		    local37 += 1

		    System.Int32 length2 = .Length

		    INSN_182D58434:

		    .Dispose()

		    [instruction error - managed method being called is null]
		    System.Int32 112 = 112

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local35 != 0)
                goto INSN_182D58546
            endif

		    [instruction error - managed method being called is null]
		    return
		endif
        

		INSN_182D5853B:

		INSN_182D58546:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	System.Void CheckIfLocalToWorldMatrixIsValid(Unity.Entities.Entity entity, Unity.Transforms.LocalToWorld& localToWorld)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z

		if (single <= Infinity)
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 position2 = .Position
		    System.Single single2 = position2.z

		    if (single2 <= Infinity)
		          = localToWorld.
		          = localToWorld.
		          = localToWorld.

		        Unity.Mathematics.float3 position3 = .Position
		        System.Single single3 = position3.z

		        if (single3 <= Infinity)
                    goto INSN_182D56E5D
                endif
		    endif
            

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		    System.String string = System.String.Concat("Position is NaN for entity: ", debugName) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_182D56E5D:
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    [instruction error - managed method being called is null]
		      = string.

		    if (string > 0x7F800000)
                goto INSN_182D56F60
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    [instruction error - managed method being called is null]
		      = string.

		    if (string > 0x7F800000)
                goto INSN_182D56F60
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    [instruction error - managed method being called is null]
		      = string.

		    if (string <= 0x7F800000)
                goto INSN_182D56FB5
            endif

		    INSN_182D56F60:

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		    System.String string2 = System.String.Concat("Right is NaN for entity: ", debugName2) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_182D56FB5:
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 forward = string2.Forward
		    System.Single single4 = forward.z

		    if (single4 > Infinity)
                goto INSN_182D570B8
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 forward2 = string2.Forward
		    System.Single single5 = forward2.z

		    if (single5 > Infinity)
                goto INSN_182D570B8
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 forward3 = string2.Forward
		    System.Single single6 = forward3.z

		    if (single6 <= Infinity)
                goto INSN_182D5710D
            endif

		    INSN_182D570B8:

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName(entityManager3, entity) //(EntityManager entityManager, Entity entity)

		    System.String string3 = System.String.Concat("Forward is NaN for entity: ", debugName3) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string3) //(Object message)

		    INSN_182D5710D:
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 up = string3.Up
		    System.Single single7 = up.z

		    if (single7 > Infinity)
                goto INSN_182D57210
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 up2 = string3.Up
		    System.Single single8 = up2.z

		    if (single8 > Infinity)
                goto INSN_182D57210
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 up3 = string3.Up
		    System.Single single9 = up3.z

		    if (single9 <= Infinity)
                goto INSN_182D57265
            endif

		    INSN_182D57210:

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.String debugName4 = UnsafeEntityManagerUtility.GetDebugName(entityManager4, entity) //(EntityManager entityManager, Entity entity)

		    System.String string4 = System.String.Concat("Up is NaN for entity: ", debugName4) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string4) //(Object message)

		    INSN_182D57265:
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    [instruction error - managed method being called is null]
		      = string4.
		      =  * .
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 forward4 = string4.Forward
		    System.Single single10 = forward4.z
		      =  * .
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 up4 = single10.Up
		      =  * .

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.String debugName5 = UnsafeEntityManagerUtility.GetDebugName(entityManager5, entity) //(EntityManager entityManager, Entity entity)

		    System.String string5 = System.String.Concat("Rotation vector is length zero for entity: ", debugName5) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string5) //(Object message)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	System.Single GetPosNeg(UnityEngine.Vector3 right, UnityEngine.Vector3 aim)

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		System.Single single2 = right.z

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ProjectOnPlane()
		System.Single single3 = aim.z
		System.Single single4 = vector3.z
		  = single3 * .
		ulong local11 = 0

		if ( <= local11)
		    return constant5
		endif
        
		return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	System.Void .ctor()
		this._AbilityRotateInDuration = 0.25

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Animator.StringToHash("bool_mounting") //(String name)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.BoolMounting = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_lookAngle") //(String name)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatLookAngle = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("float_trueAbsoluteAngleToTarget") //(String name)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatTrueAbsoluteAngleToTarget = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("float_chestTurnAngle") //(String name)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatChestTurnAngle = int324
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.<>GetEntityQuery_ForNonVampires_From()
		this.<>NonVampires_entityQuery = constant20
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant26 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("NonVampires", {'constant26' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>NonVampires_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.<>GetEntityQuery_ForVampires_From()
		this.<>Vampires_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Vampires", {'constant34' (constant value of type System.UInt16)}, local15, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Vampires_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local18[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelRendererComponent>()
		local21[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local21[1] = componentType2
		entityQueryDesc.All = local21

		[instruction error - managed method being called is null]
		this.<>SetRendererState_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant64 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetRendererState", {'constant64' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetRendererState_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForNonVampires_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<UnityEngine.Transform>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelPlayerTransformData>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForVampires_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelPlayerTransformData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<UnityEngine.Transform>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelAnimData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetRendererState_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelRendererComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


