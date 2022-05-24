Type: FadeOutObstaclesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem
		this._CollisionFilter.GroupIndex = 0
		ulong local8 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("fadeoutmode", local8) //(String key, Int32 defaultValue)
		this._FadeOutMode = int
		. = 0
		ulong local10 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local11 = 0
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 capacity, Allocator allocator)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void SetFadeOutMode(ProjectM.Presentation.FadeOutModeEnum mode)
		this._FadeOutMode = mode
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 80 = 80
		ProjectM.Presentation.FadeOutModeEnum _FadeOutMode = this._FadeOutMode

		if (_FadeOutMode != 2)
		    ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		    Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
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

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.FadeOutInfrontOfUnit> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Presentation.FadeOutInfrontOfUnit>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Presentation.CanFadeOut>()
		    Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		    ProjectM.HybridCameraData singleton = .GetSingleton<ProjectM.HybridCameraData>()
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		    ulong local30 = 0

		    System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		    if (boolean != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData.
		    endif
            
		    System.Int32 groupIndex = this._CollisionFilter.GroupIndex

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.CanFly>(local30) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18140E96B
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.CanFly componentData2 = .GetComponentData<ProjectM.CanFly>()
		    ProjectM.ModifiableFloat heightAboveObstacle = componentData2.HeightAboveObstacle
		    System.Boolean flipY = componentData2.ProximitySpeedModifier.FlipY
		    System.Single verticalAcceleration = componentData2.VerticalAcceleration

		    System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()
		    System.Int64 local50 = 1

		    INSN_18140E96B:
		    System.Int64 local51 = 1
		    Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> _Hits = this._Hits
		    Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> _UniqueHitsHashSet = this._UniqueHitsHashSet

		    .Clear()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>SphereCast_entityQuery = this.<>SphereCast_entityQuery
		    ulong local61 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18140EA01
            endif
		     += 8

		    INSN_18140EA01:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>SphereCast_profilerMarker = this.<>SphereCast_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant63 != 0)
                goto INSN_18140EB81
            endif

		    if (local51 == 0)
                goto INSN_18140EA7D
            endif
		    System.UInt32 local68 = local51 - 1

		    INSN_18140EA7D:

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local74 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_18140EAF4
            endif
		     += 8

		    INSN_18140EAF4:
		    Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant79 != 0)
                goto INSN_18140EB8C
            endif

		    .WriteToDisplayClass()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18140EB81:

		INSN_18140EB8C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Presentation.FadeOutObstaclesSystem.<>GetEntityQuery_ForSphereCast_From()
		this.<>SphereCast_entityQuery = constant15
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant25 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SphereCast", {'constant25' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SphereCast_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobRunWithoutJobSystemDelegate..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Update_CanFadeOut", {'constant35' (constant value of type System.UInt16)}, local19, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Update_CanFadeOut_profilerMarker = intPtr2
		System.Int64 local22 = 1
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local23[0] = componentType

		[instruction error - managed method being called is null]
		System.Int64 local26 = 1
		this._SingletonEntityQuery_HybridCameraData_7 = constant41
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local27[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_8 = constant48
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSphereCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.FadeOutObstacles>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	static System.Void Initialize$<>c__DisplayClass_SphereCast_RunWithoutJobSystem_00000181$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem
	static System.Void Initialize$<>c__DisplayClass_Update_CanFadeOut_RunWithoutJobSystem_00000189$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


