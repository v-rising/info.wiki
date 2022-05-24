Type: CritterGroupSystem


	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem
		System.Int32 1 = 1

		System.Int32 int32 = UnityEngine.Random.Range(1, 0x989680) //(Int32 minInclusive, Int32 maxExclusive)
		this._Random = int32

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local9[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local9[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventDestroyOnCompletion>()
		local9[2] = componentType3

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local9) //(ComponentType[] types)
		this._Archetype = entityArchetype
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local15[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local15[1] = componentType5

		[instruction error - managed method being called is null]
		this._PlayerPosQuery = constant34
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 80 = 80
		System.Int32 88 = 88
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .ToComponentDataArray<Unity.Transforms.Translation>()

		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nativeArray2 = .Reinterpret<Unity.Mathematics.float3>()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ulong local15 = 0
		System.Int32 100 = 100
		System.Int32 3 = 3

		..ctor(100, 3) //(Int32 capacity, Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ToggleActiveCritterGroups_entityQuery = this.<>ToggleActiveCritterGroups_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ToggleActiveCritterGroups_profilerMarker = this.<>ToggleActiveCritterGroups_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups>()
		System.Int64 local28 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant72 != 0)
            goto INSN_182ADB4CA
        endif

		if (local28 == 0)
            goto INSN_182ADA8CD
        endif
		System.UInt32 local31 = local28 - 1

		INSN_182ADA8CD:

		[instruction error - managed method being called is null]
		ulong local33 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local34 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local35 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local43 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182ADA9FB
        endif
		 += 8

		INSN_182ADA9FB:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups>()
		local31 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant97 != 0)
            goto INSN_182ADB4D5
        endif

		if (local31 == 0)
            goto INSN_182ADAA83
        endif
		System.UInt32 local50 = local31 - 1
		local31 = local50
		if ( == 463) local31 = local50

		INSN_182ADAA83:

		.WriteToDisplayClass()

		.Dispose()
		throw new System.MissingMethodException()
		ulong local53 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local54 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Core.TimeData time = .Time
		System.Single deltaTime = time.DeltaTime

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local62 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182ADABA4
        endif
		 += 8

		INSN_182ADABA4:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = CritterGroupSystem/<>c__DisplayClass_DestroyCritters.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<CritterGroupSystem/<>c__DisplayClass_DestroyCritters>()
		ulong local67 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant124 != 0)
            goto INSN_182ADB4E0
        endif

		.WriteToDisplayClass()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182ADAF7D
        endif

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.CritterGroup componentData = .GetComponentData<ProjectM.CritterGroup>()
		  = componentData.
		System.Single activationZoneRadius = componentData.ActivationZoneRadius
		System.Single currentAliveTime = componentData.CurrentAliveTime
		System.Boolean isTemporary = componentData.IsTemporary

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		.SetComponentData<ProjectM.CritterGroup>()

		if (entityManager3 <= 0)
            goto INSN_182ADAF52
        endif
		Unity.Entities.EntityDataAccess* local83 = entityManager3.m_EntityDataAccess

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.Entity entity = .Instantiate(item2) //(Entity srcEntity)

		T item3 = .Item
		  = .

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		.SetComponentData<Unity.Transforms.Translation>(entity, local35) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		.SetComponentData<Unity.Transforms.Rotation>()
		ulong local100 = 0

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		.SetComponentData<ProjectM.Hybrid.HybridModelSeed>(entity, local100) //(Entity entity, T componentData)
		local67 += 1

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.CritterDataBuffer> buffer = .GetBuffer<ProjectM.CritterDataBuffer>()

		System.Int32 int32 = .Add(entity) //(T elem)

		if (entityManager3 != 0)
            goto INSN_182ADAD66
        endif

		INSN_182ADAF52:
		local67 += 1

		System.Int32 length2 = .Length
		ulong local109 = 0

		INSN_182ADAF7D:

		.Dispose()

		.Dispose()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_182ADB31F
        endif

		Unity.Entities.Entity item4 = .Item

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		ProjectM.CritterGroup componentData4 = .GetComponentData<ProjectM.CritterGroup>()
		  = componentData4.
		ulong local116 = 0
		ulong local118 = 0

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		Unity.Entities.Entity entity2 = .CreateEntity(local118) //(EntityArchetype archetype)

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		Unity.Transforms.LocalToWorld componentData5 = .GetComponentData<Unity.Transforms.LocalToWorld>()
		  = componentData5.
		  = componentData5.
		  = componentData5.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z

		Unity.Entities.EntityManager entityManager14 = .EntityManager
		ulong local132 = 0
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3
		Unity.Mathematics.float4 float44 = float4x4.c1
		Unity.Mathematics.float4 float45 = float4x4.c2
		Unity.Mathematics.float4 float46 = float4x4.c3

		.SetComponentData<Unity.Transforms.LocalToWorld>()

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		.SetComponentData<ProjectM.Audio.StudioEvent>()
		local109 += 1

		System.Int32 length4 = .Length

		INSN_182ADB31F:

		.Dispose()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_182ADB408
        endif

		T item5 = .Item
		  = .

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.CritterDataBuffer> buffer2 = .GetBuffer<ProjectM.CritterDataBuffer>()

		.RemoveAt(single) //(Int32 index)

		Unity.Entities.EntityManager entityManager17 = .EntityManager
		ulong local160 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager17, local53, local160) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		local109 += 1

		System.Int32 length6 = .Length

		INSN_182ADB408:

		.Dispose()

		System.Int32 length7 = .Length

		if (length7 <= 0)
            goto INSN_182ADB485
        endif

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		Unity.Entities.Entity item6 = .Item
		ulong local167 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager18, item6, local167) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		local109 += 1

		System.Int32 length8 = .Length

		INSN_182ADB485:

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_182ADB4CA:

		INSN_182ADB4D5:

		INSN_182ADB4E0:



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ToggleActiveCritterGroups_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ToggleActiveCritterGroups", {'constant45' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ToggleActiveCritterGroups_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 3
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterDataBuffer>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local25[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local25[2] = componentType5
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>UpdateCritterGroups_entityQuery = constant70
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant80 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCritterGroups", {'constant80' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCritterGroups_profilerMarker = intPtr2
		System.Int64 local39 = 1
		Unity.Entities.EntityQueryDesc[] local40 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local40[0] = entityQueryDesc3
		System.Int64 local43 = 2
		Unity.Entities.ComponentType[] local44 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local44[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterDataBuffer>()
		local44[1] = componentType7
		entityQueryDesc3.All = local44

		[instruction error - managed method being called is null]
		this.<>DestroyCritters_entityQuery = constant102
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local50 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local50, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		CritterGroupSystem/<>c__DisplayClass_DestroyCritters.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = CritterGroupSystem/<>c__DisplayClass_DestroyCritters.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		CritterGroupSystem/<>c__DisplayClass_DestroyCritters.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant112 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DestroyCritters", {'constant112' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DestroyCritters_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForToggleActiveCritterGroups_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCritterGroups_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterDataBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroyCritters_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterGroup>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterDataBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static System.Void Initialize$<>c__DisplayClass_ToggleActiveCritterGroups_RunWithoutJobSystem_00000053$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateCritterGroups_RunWithoutJobSystem_0000005C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem
	static System.Void Initialize$<>c__DisplayClass_DestroyCritters_RunWithoutJobSystem_00000065$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


