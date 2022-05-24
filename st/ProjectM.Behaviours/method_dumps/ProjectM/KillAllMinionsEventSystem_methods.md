Type: KillAllMinionsEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PostUpdateBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._PostUpdateBarrier = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 568
		ulong local5 = 0
		System.Int64 local6 = 440
		ProjectM.SpawnBarrier local7 = this._SpawnBarrier
		ulong local8 = 0

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier local9 = this._DestroyBarrier
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ProjectM.PostUpdateBarrier local11 = this._PostUpdateBarrier
		ulong local12 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabCollectionSystem local13 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local14 = local13._PrefabGuidToEntityMap
		ulong local15 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local16 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int32 2 = 2
		System.Int32 local17 = local16.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.KillAllMinionsEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		this._Query = constant27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.KillAllMinionsEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001F5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


