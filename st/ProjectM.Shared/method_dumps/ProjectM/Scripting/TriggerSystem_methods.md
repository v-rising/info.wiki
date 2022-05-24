Type: TriggerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> get_TriggerData()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	System.Void OnCreate()
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._TriggerData = 
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._AllHits = 
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._Result = 
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._TempColliderHits = 
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._TempDistanceHits = 
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._TempEntityHits = 

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem2 = world2.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x2240
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0xBD0
		ulong local6 = 0
		System.Int64 local7 = 760
		ulong local8 = 0
		System.Int64 local9 = 656
		ulong local10 = 0
		System.Int64 local11 = 0xBD0
		ulong local12 = 0
		ulong local13 = 0
		System.Int64 local14 = 720
		ProjectM.CollisionSystem local15 = this._CollisionSystem
		ulong local16 = 0

		Unity.Physics.CollisionWorld local17 = local15.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local18 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		Unity.Physics.Broadphase local19 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.

		.Clear()

		.Clear()

		.Clear()
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> local20 = this._TempColliderHits
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> local21 = this._TempDistanceHits
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> local22 = this._TempEntityHits
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> local23 = this._AllHits
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerSystem/Result> local24 = this._Result
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> local25 = this._TriggerData
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local26 = 0

		ProjectM.TeamChecker local27 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local28 = local27._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.Trigger>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.Trigger_OverlappingSphere>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OverlappingSphere_entityQuery = constant36
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OverlappingSphere", {'constant46' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OverlappingSphere_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant56 = 1
		ulong local27 = 0
		ulong local28 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckTriggers", {'constant56' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckTriggers_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_BRST.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_BRST.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_BRST.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate4
		System.Int32 constant66 = 1
		ulong local36 = 0
		ulong local37 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BRST", {'constant66' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BRST_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOverlappingSphere_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.Trigger>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.Trigger_OverlappingSphere>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	static System.Void Initialize$<>c__DisplayClass_OverlappingSphere_RunWithoutJobSystem_0000138E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	static System.Void Initialize$<>c__DisplayClass_CheckTriggers_RunWithoutJobSystem_00001396$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem
	static System.Void Initialize$<>c__DisplayClass_BRST_RunWithoutJobSystem_0000139C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


