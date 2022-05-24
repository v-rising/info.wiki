Type: ScrollingCombatTextParentBinderSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	Unity.Collections.NativeArray`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> get_Entries()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		this. = constant6
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local2 = 0
		this._Entries = local1
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._SctMessagesToDestroy = local2

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2
		ulong local9 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalControlled>()
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ScrollingCombatText' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ScrollingCombatTextMessage' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[1] = componentType2

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void OnStopRunning()
		ulong local2 = 0

		.Clear()

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Shared.DestroyUtility.Destroy()
		    throw new System.MissingMethodException()

		    if (constant14 != 0)
                goto INSN_18168A1D3
            endif
		endif
        
		return

		INSN_18168A1D3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local5 = 0
		UnityEngine.Canvas _HudCanvas = this._HudCanvas
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_HudCanvas, local9) //(Object x, Object y)

		if (boolean == False)

		    .Clear()

		    .Clear()
		    Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> _Entries = this._Entries
		    Unity.Mathematics.Random _Random = this._Random
		    ulong local14 = 0

		    System.Single time = UnityEngine.Time.time
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		    Unity.Entities.Entity sCTCollection = _PrefabCollectionSystem2.SCTCollection

		    ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		    ProjectM.PrefabGUID needExplosives_Type = componentData.NeedExplosives_Type
		    ProjectM.PrefabGUID healing_Type = componentData.Healing_Type
		    ProjectM.PrefabGUID generic_Type = componentData.Generic_Type
		    ProjectM.PrefabGUID castFailResult_Type = componentData.CastFailResult_Type
		    ProjectM.PrefabGUID pvPProtectedIN_Type = componentData.PvPProtectedIN_Type
		      = componentData.

		    ProjectM.HybridCameraData singleton = .GetSingleton<ProjectM.HybridCameraData>()
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ulong local39 = 0
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob1_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant51 != 0)
                goto INSN_18168A75A
            endif

		    .WriteToDisplayClass()

		    System.Int32 length = local11.Length

		    if (length > 0)

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            

		    .Dispose()
		else

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		    ulong local61 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local61, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local61) //(IntPtr markerPtr)

		    if (constant71 != 0)
                goto INSN_18168A771
            endif

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_18168A75A:

		INSN_18168A771:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Boolean TryMergeSCTTexts(Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> entries, ProjectM.UI.ScrollingCombatTextParentMapper/EntryData& newEntry, Unity.Entities.Entity entity, Unity.Collections.NativeList`1<Unity.Entities.Entity> sctMessagesToDestroy, Unity.Collections.NativeList`1<Unity.Entities.Entity> sctEntryList, System.Single& addValue)
		ulong local7 = 0

		System.Int32 length = entries.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (length == 0)
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        System.Int64 local11 = 5
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (length != 0)
                    goto INSN_18168A940
                endif
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (local11 == 0)
                    goto INSN_18168AA42
                endif

		        [instruction error - managed method being called is null]

		        if (local11 == 0)
                    goto INSN_18168AA42
                endif

		        INSN_18168AA42:
		        local7 += 1

		        System.Int32 length2 = entries.Length
		    endif
            
		    ulong local18 = 0
		    return local18
		    newEntry.Value = 0

		    entries.RemoveAt(local7) //(Int32 index)

		    Unity.Entities.Entity item2 = .Item

		    .Add()

		    .RemoveAt(local7) //(Int32 index)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ScrollingCombatText>()
		local17[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ScrollingCombatTextMessage>()
		local17[1] = componentType3
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant63 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant62
		this._SCTQuery = constant64

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant63' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local24[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_36 = constant73
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local27[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_37 = constant82
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ScrollingCombatText>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ScrollingCombatTextMessage>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


