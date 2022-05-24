Type: RadialZoneSystem_Garlic_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem = world.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 376
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 272
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 216
		ProjectM.Network.UserActivityGridSystem local10 = this._UserActivityGridSystem
		ulong local11 = 0

		ProjectM.Network.UserActivityGrid local12 = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> local14 = local12.BitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> local15 = local12.UserPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local16 = local12.UserEntityFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local17 = local12.ControlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> local18 = local12.UserEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> local19 = local12.ControlledEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> local20 = local12.InputDataEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 local21 = local12.Offset
		ulong local22 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local23 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local24 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> local25 = .GetComponentDataFromEntity<ProjectM.CanFly>()
		Unity.Entities.LookupCache local27 = local25.m_Cache
		ulong local28 = 0
		ulong local29 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local30 = base.Entities
		ulong local31 = 0
		System.Int64 local32 = 272
		ulong local33 = 0

		.ScheduleTimeInitialize(this, local28) //(RadialZoneSystem_Garlic_Server componentSystem, <>c__DisplayClass5_0& displayClass)
		ulong local34 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local35 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local36 = 0

		System.Boolean local37 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local37 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local38 = ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local39 = 0
		Unity.Profiling.ProfilerMarker local40 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local42 = 1
		ulong local43 = 0
		ulong local44 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant40 != 0)
            goto INSN_1828F95F1
        endif

		if (local42 == 0)
            goto INSN_1828F929A
        endif
		System.UInt32 local45 = local42 - 1

		INSN_1828F929A:
		ulong local46 = 0

		[instruction error - managed method being called is null]
		ulong local47 = 0

		[instruction error - managed method being called is null]
		ulong local48 = 0
		ulong local49 = 0

		.ScheduleTimeInitialize()
		ulong local50 = 0

		.CompleteDependency()
		ulong local51 = 0

		System.Boolean local52 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local52 == False)
            goto INSN_1828F9335
        endif
		 += 8

		INSN_1828F9335:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local53 = ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local54 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1>(local48, local35, local53) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local56 = 0
		ulong local57 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local48) //(IntPtr markerPtr)

		if (constant55 != 0)
            goto INSN_1828F95FC
        endif
		ulong local58 = 0

		.WriteToDisplayClass(local28) //(<>c__DisplayClass5_0& displayClass)
		ulong local59 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local60 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local61 = 2
		System.Int32 local62 = local60.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local14[0] = entityQueryDesc
		System.Int64 local17 = 2
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()
		local18[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local18[1] = componentType2
		entityQueryDesc.All = local18

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant43
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant53 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant53' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.GarlicArea>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.RadialZone_Environment_Data>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002D69$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00002D72$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


