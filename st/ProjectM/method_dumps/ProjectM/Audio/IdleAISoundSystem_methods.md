Type: IdleAISoundSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	ProjectM.Audio.StudioEventStopModeEnum ConvertFromIdleAIStop(ProjectM.Audio.IdleAIStudioEventStopModeEnum stopModeEnum)

		if (stopModeEnum != 0)

		    if (stopModeEnum != 1)
		        return 3
		    endif
            
		    return 1
		endif
        
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Attach>()
		local7[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventDestroyOnCompletion>()
		local7[3] = componentType4

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local7) //(ComponentType[] types)
		this._Archetype = entityArchetype
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 80 = 80
		System.Int32 80 = 80
		ulong local5 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		System.Boolean isInitialized = StudioManager.IsInitialized

		if (isInitialized != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local14 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local18 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(local14, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local24 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local14) //(IntPtr markerPtr)

		    if (constant58 != 0)
                goto INSN_184ACF7C1
            endif

		    if (local24 == 0)
                goto INSN_184ACE7E3
            endif
		    System.UInt32 local28 = local24 - 1

		    INSN_184ACE7E3:

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    ..ctor()

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local36 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_184ACE89A
            endif
		     += 8

		    INSN_184ACE89A:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>(local33, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local28 += 1
		    ulong local41 = 0
		    System.Int32 3 = 3

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local33) //(IntPtr markerPtr)

		    if (local28 != 0)
                goto INSN_184ACF7CC
            endif

		    if (local28 == 0)
                goto INSN_184ACE964
            endif
		    System.UInt32 local43 = local28 - 1
		    local28 = local43
		    if ( == 345) local28 = local43

		    INSN_184ACE964:

		    [instruction error - managed method being called is null]

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_184ACF042
            endif

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Audio.IdleAISoundBuffer>(item) //(Entity entity)

		    if (boolean == False)
                goto INSN_184ACEF6A
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer> buffer = .GetBuffer<ProjectM.Audio.IdleAISoundBuffer>()

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    Unity.Transforms.LocalToWorld componentData = .GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData.
		      = componentData.
		      = componentData.

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_184ACEF42
            endif

		    T item2 = .Item
		      = .
		      = .

		    if (constant102 != 0)
                goto INSN_184ACEF36
            endif

		    if (constant102 == 0)
                goto INSN_184ACEB78
            endif

		    if (constant102 == 1)
                goto INSN_184ACEB71
            endif

		    INSN_184ACEB71:

		    INSN_184ACEB78:
		    System.Int64 local70 = 2
		      = .

		    ..ctor(item2) //(T value)

		    ..ctor(item2) //(T value)
		    ulong local72 = 0
		    ulong local75 = 0

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    Unity.Entities.Entity entity = .CreateEntity(local75) //(EntityArchetype archetype)

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Mathematics.float3 position = .Position
		    System.Single single = position.z
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    Unity.Mathematics.float4 float42 = float4x4.c2
		    Unity.Mathematics.float4 float43 = float4x4.c3

		    .SetComponentData<Unity.Transforms.LocalToWorld>()

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    .SetComponentData<ProjectM.Audio.StudioEvent>()

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    .SetComponentData<ProjectM.Attach>()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer> buffer2 = .GetBuffer<ProjectM.Audio.IdleAISoundBuffer>()

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    Unity.Transforms.LocalToWorld componentData2 = .GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    .set_Item()

		    INSN_184ACEF36:
		    local41 += 1

		    INSN_184ACEF42:

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.Audio.UninitializedAISound>(item) //(Entity entity)

		    INSN_184ACEF6A:

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>(item) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_184ACEFCF
            endif

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    ProjectM.PrefabGUID componentData3 = .GetComponentData<ProjectM.PrefabGUID>(item) //(Entity entity)

		    System.String string = .ToString()

		    INSN_184ACEFCF:

		    System.String string2 = System.String.Concat("An entity with UninitializedAISound tag did not have an IdleAISoundBuffer, this shouldn't be possible. Entity Prefab Guid Hash: ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    local41 += 1

		    System.Int32 length3 = .Length

		    INSN_184ACF042:

		    .Dispose()
		    ulong local122 = 0

		    ..ctor(3) //(Allocator allocator)

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local127 = 0

		    System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled3 == False)
                goto INSN_184ACF0E3
            endif
		     += 8

		    INSN_184ACF0E3:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro>()
		    local28 += 1
		    System.Int32 3 = 3

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local28 != 0)
                goto INSN_184ACF7D7
            endif

		    if (local28 == 0)
                goto INSN_184ACF184
            endif
		    System.UInt32 local134 = local28 - 1
		    local28 = local134
		    if ( == 0x559) local28 = local134

		    INSN_184ACF184:

		    [instruction error - managed method being called is null]
		    ulong local136 = 0

		    ..ctor(3) //(Allocator allocator)

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local141 = 0

		    System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled4 == False)
                goto INSN_184ACF226
            endif
		     += 8

		    INSN_184ACF226:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath>()
		    ulong local146 = 0
		    System.Int32 3 = 3

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local28 != 0)
                goto INSN_184ACF7E2
            endif

		    .WriteToDisplayClass()

		    Unity.Entities.BufferFromEntity`1<ProjectM.Audio.IdleAISoundBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Audio.IdleAISoundBuffer>()
		      = bufferFromEntity.

		    ..ctor(3) //(Allocator allocator)
		    ulong local152 = 0

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_184ACF680
            endif

		    if (local152 == 0)
                goto INSN_184ACF36F
            endif

		    Unity.Entities.BufferFromEntity`1<ProjectM.Audio.IdleAISoundBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Audio.IdleAISoundBuffer>()
		      = bufferFromEntity2.

		    INSN_184ACF36F:

		    T item3 = .Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		    if (local28 == 0)
                goto INSN_184ACF637
            endif

		    if (local28 == 0)
                goto INSN_184ACF50A
            endif

		    if (local28 != 1)
                goto INSN_184ACF660
            endif

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_184ACF660
            endif

		    T item5 = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item5 == 0)
                goto INSN_184ACF4EA
            endif

		    if (item5 == 2)
                goto INSN_184ACF4EA
            endif

		    .Add()

		    .set_Item()

		    INSN_184ACF4EA:
		    local146 += 1

		    System.Int32 length6 = .Length

		    INSN_184ACF50A:

		    System.Int32 length7 = .Length

		    if (length7 <= 0)
                goto INSN_184ACF660
            endif

		    T item6 = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item6 == 0)
                goto INSN_184ACF61A
            endif

		    if (item6 == 1)
                goto INSN_184ACF61A
            endif

		    .Add()

		    INSN_184ACF61A:
		    local146 += 1

		    System.Int32 length8 = .Length

		    INSN_184ACF637:

		    Unity.Entities.EntityManager entityManager14 = .EntityManager
		    ulong local175 = 0

		    System.Boolean boolean4 = .AddComponentData<ProjectM.Audio.UninitializedAISound>(local146, local175) //(Entity entity, T componentData)

		    INSN_184ACF660:
		    local146 += 1

		    System.Int32 length9 = .Length

		    INSN_184ACF680:

		    .Dispose()

		    System.Int32 length10 = .Length

		    if (length10 <= 0)
                goto INSN_184ACF6F8
            endif

		    Unity.Entities.EntityManager entityManager15 = .EntityManager

		    Unity.Entities.Entity item7 = .Item
		    ulong local184 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager15, item7, local184) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		    local146 += 1

		    System.Int32 length11 = .Length

		    INSN_184ACF6F8:

		    .Dispose()

		    System.Int32 length12 = .Length

		    if (length12 <= 0)
                goto INSN_184ACF777
            endif

		    Unity.Entities.EntityManager entityManager16 = .EntityManager

		    Unity.Entities.Entity item8 = .Item

		    System.Boolean boolean5 = .RemoveComponent<ProjectM.Audio.IdleAISoundBuffer>(item8) //(Entity entity)
		    local146 += 1

		    System.Int32 length13 = .Length

		    INSN_184ACF777:

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant48 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant48' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 1
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.UninitializedAISound>()
		local26[0] = componentType3
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant64
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant74 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant74' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		if (constant75 == local18)
		endif
        
		System.Int64 local38 = 1
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local39[0] = entityQueryDesc3
		System.Int64 local42 = 3
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISound>()
		local43[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local43[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local43[2] = componentType6
		entityQueryDesc3.All = local43

		[instruction error - managed method being called is null]
		this.<>IdleAISound_OnAggro_entityQuery = constant96
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local50 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local50, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant106 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("IdleAISound_OnAggro", {'constant106' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>IdleAISound_OnAggro_profilerMarker = intPtr3
		System.Int64 local57 = 1
		Unity.Entities.EntityQueryDesc[] local58 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local58[0] = entityQueryDesc4
		System.Int64 local61 = 3
		Unity.Entities.ComponentType[] local62 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local62[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local62[1] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local62[2] = componentType9
		entityQueryDesc4.All = local62

		[instruction error - managed method being called is null]
		this.<>IdleAISound_OnDeath_entityQuery = constant128
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local69 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local69, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local73 = 0
		ulong local74 = 0
		System.Int32 constant138 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("IdleAISound_OnDeath", {'constant138' (constant value of type System.UInt16)}, local73, local74) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>IdleAISound_OnDeath_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.UninitializedAISound>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForIdleAISound_OnAggro_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISound>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForIdleAISound_OnDeath_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.IdleAISoundBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000027EC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000027F5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static System.Void Initialize$<>c__DisplayClass_IdleAISound_OnAggro_RunWithoutJobSystem_000027FE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem
	static System.Void Initialize$<>c__DisplayClass_IdleAISound_OnDeath_RunWithoutJobSystem_00002807$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


