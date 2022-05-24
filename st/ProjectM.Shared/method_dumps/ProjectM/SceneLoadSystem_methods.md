Type: SceneLoadSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	Unity.Collections.NativeList`1<Unity.Entities.Entity> get_WaitingForScenes()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	Unity.Entities.Entity LoadSceneAsync(Unity.Scenes.SubScene subScene, System.String tag, System.Boolean waitForSceneLoad, ProjectM.LoadToTargetWorld loadToTargetWorld, Unity.Scenes.SceneSystem/LoadParameters loadParameters)
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(subScene, local8) //(Object x, Object y)

		if (boolean == False)
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem
		    Unity.Entities.Hash128 _SceneGUID = subScene._SceneGUID

		    Unity.Entities.Entity entity = _SceneSystem.LoadSceneAsync(local8, local7) //(Hash128 sceneGUID, LoadParameters parameters)
		    System.Object[] local14 = new System.Object[5]

		    Unity.Entities.World world = base.World
		    System.String Name = world.<Name>k__BackingField

		    if (Name != 0)

		        if (world == 0)
                    goto INSN_1815329E2
                endif
		    endif
            
		    local14[0] = Name

		    if (tag == 0)
                goto INSN_18153253F
            endif

		    if (world == 0)
                goto INSN_181532A02
            endif

		    INSN_18153253F:
		    local14[1] = tag

		    if (world == 0)
                goto INSN_18153258C
            endif

		    if (world == 0)
                goto INSN_181532A22
            endif

		    INSN_18153258C:
		    local14[2] = world

		    if (world == 0)
                goto INSN_1815325D8
            endif

		    if (world == 0)
                goto INSN_181532A42
            endif

		    INSN_1815325D8:
		    local14[3] = world

		    if (entity == 0)
                goto INSN_18153262B
            endif

		    if (entity == 0)
                goto INSN_181532A62
            endif

		    INSN_18153262B:
		    local14[4] = entity

		    System.String string = System.String.Format("[{0}] LoadSceneAsync Request '{1}', WaitForSceneLoad: {2}, SceneEntity: {3}:{4}", local14) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    Unity.Entities.PostLoadCommandBuffer postLoadCommandBuffer = new Unity.Entities.PostLoadCommandBuffer()

		    postLoadCommandBuffer..ctor()
		    System.Int32 4 = 4
		    System.Int32 1 = 1

		    postLoadCommandBuffer..ctor(4, 1) //(Allocator label, PlaybackPolicy playbackPolicy)
		    postLoadCommandBuffer.CommandBuffer = _SceneGUID
		    Unity.Scenes.SceneSystem _SceneSystem2 = this._SceneSystem

		    Unity.Entities.EntityManager entityManager = _SceneSystem2.EntityManager

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<Unity.Entities.PostLoadCommandBuffer>(entityManager, entity, postLoadCommandBuffer) //(EntityManager manager, Entity entity, T componentData)

		    Unity.Entities.Entity entity2 = .CreateEntity()

		    .AddComponent<ProjectM.LoadToTargetWorld>()

		    if (waitForSceneLoad == False)
                goto INSN_181532810
            endif
		    this._HasQueuedRequestThisFrame = True

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = this.AddComponent<ProjectM.WaitingForSceneLoad>(entity) //(Entity entity)

		    System.Boolean autoLoad = this.AutoLoad
		    System.Boolean local35 = autoLoad == False

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WaitForTargetSceneLoad' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    ulong local43 = 0
		    local38[0] = componentType

		    Unity.Entities.Entity entity3 = typeFromHandle.CreateEntity(local38) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    this.SetComponentData<ProjectM.SceneLoadSystem/WaitForTargetSceneLoad>(entity3, local43) //(Entity entity, T componentData)

		    INSN_181532810:
		    return entity
		endif
        
		System.String[] local47 = new System.String[5]

		if ("[" == 0)
            goto INSN_181532877
        endif

		if ("[" == 0)
            goto INSN_181532A98
        endif

		INSN_181532877:
		local47[0] = "["

		Unity.Entities.World world2 = base.World
		System.String Name2 = world2.<Name>k__BackingField

		if (Name2 == 0)
            goto INSN_1815328C4
        endif

		if (world2 == 0)
            goto INSN_181532AB8
        endif

		INSN_1815328C4:
		local47[1] = Name2

		if ("] LoadSceneAsync - Expected SubScene '" == 0)
            goto INSN_181532908
        endif

		if ("] LoadSceneAsync - Expected SubScene '" == 0)
            goto INSN_181532AD8
        endif

		INSN_181532908:
		local47[2] = "] LoadSceneAsync - Expected SubScene '"

		if (tag == 0)
            goto INSN_18153293E
        endif

		if ("] LoadSceneAsync - Expected SubScene '" == 0)
            goto INSN_181532AF8
        endif

		INSN_18153293E:
		local47[3] = tag

		if ("' is null" == 0)
            goto INSN_181532982
        endif

		if ("' is null" == 0)
            goto INSN_181532B18
        endif

		INSN_181532982:
		local47[4] = "' is null"

		System.String string2 = System.String.Concat(local47) //(String[] values)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local54 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_1815329E2:

		INSN_181532A02:

		INSN_181532A22:

		INSN_181532A42:

		INSN_181532A62:

		INSN_181532A98:

		INSN_181532AB8:

		INSN_181532AD8:

		INSN_181532AF8:

		INSN_181532B18:



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void WarmupSceneWithoutLoading(Unity.Scenes.SubScene subScene, System.String tag, System.Boolean waitForSceneLoad)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(subScene, local5) //(Object x, Object y)

		if (boolean == False)
		    Unity.Entities.Hash128 _SceneGUID = subScene._SceneGUID
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem
		    ulong local9 = 0

		    Unity.Entities.Entity entity = _SceneSystem.LoadSceneAsync()

		    System.Boolean autoLoad = .AutoLoad
		    System.Boolean local16 = autoLoad == False

		    if (waitForSceneLoad != False)
		        this._HasQueuedRequestThisFrame = True

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WaitForTargetSceneLoad' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local19[0] = componentType

		        Unity.Entities.Entity entity2 = .CreateEntity(local19) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        .SetComponentData<ProjectM.SceneLoadSystem/WaitForTargetSceneLoad>()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.String GetSceneName(Unity.Entities.Hash128 sceneGUID, System.String tag)

		System.String string = System.String.Format("{0} ({1})", "{0} ({1})", tag) //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void WarmupSceneWithoutLoading(Unity.Entities.Hash128 sceneGUID, System.String tag, System.Boolean waitForSceneLoad)
		Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem
		ulong local5 = 0

		Unity.Entities.Entity entity = _SceneSystem.LoadSceneAsync()

		System.Boolean autoLoad = .AutoLoad
		System.Boolean local13 = autoLoad == False

		if (waitForSceneLoad != False)
		    this._HasQueuedRequestThisFrame = True

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WaitForTargetSceneLoad' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local16[0] = componentType

		    Unity.Entities.Entity entity2 = .CreateEntity(local16) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    .SetComponentData<ProjectM.SceneLoadSystem/WaitForTargetSceneLoad>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Boolean IsLoading()

		if (this._HasQueuedRequestThisFrame != False)
		    return True
		endif
        

		System.Int32 length = .Length
		System.Boolean local2 = length > 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._WaitingForScenes = local1

		Unity.Entities.World world = base.World

		Unity.Scenes.SceneSystem existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystem>()
		this._SceneSystem = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void OnUpdate()
		ulong local2 = 0
		this._HasQueuedRequestThisFrame = local2

		.Clear()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    ulong local8 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)
		    ulong local9 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem

		    Unity.Entities.World world = base.World
		    System.String Name = world.<Name>k__BackingField

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant36 != 0)
                goto INSN_181533147
            endif

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit(local9) //(NativeList`1 nativeList)

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit(local9) //(NativeList`1 nativeList)

		    .RemoveComponent<ProjectM.WaitingForSceneLoad>()

		    .Dispose()

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181533147:



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SceneLoadSystem/WaitForTargetSceneLoad>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		this._WaitForLoadQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant35' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SceneLoadSystem/WaitForTargetSceneLoad>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


