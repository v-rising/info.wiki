Type: PickingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	System.Void OnUpdate()
		System.Int32 88 = 88
		ulong local5 = 0
		ulong local8 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HybridCameraData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.HybridCameraData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local19 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local25 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant29 != 0)
            goto INSN_184A495F4
        endif

		if (local25 == 0)
            goto INSN_184A493AF
        endif
		System.UInt32 local27 = local25 - 1

		INSN_184A493AF:

		.WriteToDisplayClass()

		if ( == 0)
            goto INSN_184A495D2
        endif

		Unity.Physics.CollisionWorld collisionWorldAndComplete = .GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PickParentTag> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Physics.PickParentTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Parent>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Physics.PhysicsParent>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local50 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_184A4955C
        endif
		 += 8

		INSN_184A4955C:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant59 != 0)
            goto INSN_184A495FF
        endif

		.WriteToDisplayClass()

		INSN_184A495D2:
		return
		throw new System.NullReferenceException()

		INSN_184A495F4:

		INSN_184A495FF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	static System.Boolean TryPick(Unity.Mathematics.float3 cameraPos, Unity.Mathematics.float3 mouseWorldPos, Unity.Physics.CollisionWorld& collisionWorld, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PickParentTag> getPickParentTag, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent> getParent, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, ProjectM.Physics.Pick& pick, ProjectM.Physics.CollisionFilterFlags collidesWith)
		ulong local8 = 0
		System.Int32 120 = 120
		System.Single single = cameraPos.z

		.set_Start()
		System.Single single2 = mouseWorldPos.z

		.set_End()

		System.Boolean boolean = ProjectM.Physics.Raycasting.Single()

		if (boolean == False)
		    ulong local16 = 0
		    boolean.m_value = local16
		    boolean. = local16
		    boolean. = local16
		    boolean. = local16
		    boolean. = local16
		else
		      = boolean.

		    ProjectM.Physics.Raycasting.RemapHitToPhysicsParent()

		    System.Boolean boolean2 = getPickParentTag.HasComponent(local8) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = getPickParentTag.HasComponent(local8) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Transforms.Parent item = getPickParentTag.Item
		        endif
                

		        Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = .Bodies
		         += constant32

		        Unity.Physics.Collider value = .Value

		        [instruction error - managed method being called is null]
		        value.m_Header = local8
		        value. = local8
		        value. = single2
		        System.Int64 local27 = 1
		    endif
            
		    return local27



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraUser>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Picker>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraUser>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Picker>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002355$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000235E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


