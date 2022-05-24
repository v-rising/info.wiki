Type: BuffOnConnectionStatusSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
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
		ulong local10 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local11 = 0
		this._ToInstantiate = local10
		System.Int32 4 = 4

		..ctor()
		this._ToDestroy = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 376
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 216
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		Unity.Entities.EntityManager local10 = base.EntityManager
		ProjectM.PrefabCollectionSystem local11 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local12 = local11._PrefabGuidToEntityMap
		Unity.Collections.NativeList`1<System.ValueTuple`2<Unity.Entities.Entity,Unity.Entities.Entity>> local13 = this._ToInstantiate
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local14 = this._ToDestroy
		ulong local15 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local16 = base.Entities
		ulong local17 = 0
		System.Int64 local18 = 216
		ulong local19 = 0

		.ScheduleTimeInitialize()
		ulong local20 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local21 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local22 = 0

		System.Boolean local23 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local23 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local24 = ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local25 = 0
		Unity.Profiling.ProfilerMarker local26 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local27 = 0
		ulong local28 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant25 != 0)
            goto INSN_1847BCFF3
        endif
		ulong local29 = 0

		.WriteToDisplayClass()

		System.Int32 local30 = .Length

		if (local30 <= 0)
            goto INSN_1847BCD93
        endif

		Unity.Collections.NativeArray`1<T> local31 = Unity.Collections.NativeList`1.op_Implicit()
		ulong local33 = 0
		ulong local34 = 0

		ProjectM.Shared.DestroyUtility.Destroy()

		.Clear()

		INSN_1847BCD93:

		System.Int32 local35 = .Length

		if (local35 <= 0)
            goto INSN_1847BCFCF
        endif
		ulong local36 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local37 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local38 = 2
		System.Int32 local39 = local37.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuffOnConnectionStatusElement>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuffOnConnectionStatusElement>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000797$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


