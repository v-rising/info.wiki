Type: TutorialSystem


	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		base.RequireSingletonForUpdate<ProjectM.Network.LocalUser>()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalCharacter>()
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UICanvasBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local9[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 1000) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void OnDestroy()
		ProjectM.UI.TutorialParent _TutorialParent = this._TutorialParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_TutorialParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.TutorialParent _TutorialParent2 = this._TutorialParent

		    UnityEngine.GameObject gameObject = _TutorialParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		this._InputState = constant1
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		this._InputState = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		this._InputState = inputsUpInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		this._InputState = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		this._InputState = single
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState = mouseWorldPositionPlayerPlane
		  = inputState.
		this._InputState = single2
		  = inputState.
		this._InputState = mouseWorldPositionPlayerPlane
		this._InputState = single2

		System.Boolean isInputPressed = .IsInputPressed()

		if (isInputPressed != False)
		    this._UsedCameraTimer = 1800
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		ProjectM.UI.TutorialParent _TutorialParent = this._TutorialParent
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_TutorialParent, local10) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		    System.Int64 local22 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant40 != 0)
                goto INSN_180FCC3DF
            endif

		    if (local22 != 0)
		        System.UInt32 local24 = local22 - 1
		    endif
            
		    ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		    ulong local27 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_InventorySubMenu, local27) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_180FCA5D7
            endif

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		    ulong local31 = 0

		    .ScheduleTimeInitialize(this) //(TutorialSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob1>(local31, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local3 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local31) //(IntPtr markerPtr)

		    if (constant57 != 0)
                goto INSN_180FCC3EA
            endif

		    if (local3 == 0)
                goto INSN_180FCA5D7
            endif
		    System.Int32 -1 = 4294967295

		    INSN_180FCA5D7:

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		    if (boolean3 == False)
                goto INSN_180FCC344
            endif

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked

		    if (constant69 != 0)
                goto INSN_180FCC36A
            endif

		    if (constant68 == 0)
                goto INSN_180FCA680
            endif

		    if (constant69 == 0)
                goto INSN_180FCA680
            endif

		    TutorialUtilities.CompleteTutorialObjective()

		    INSN_180FCA680:
		    ulong local48 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		    if (gameClient != 0)
                goto INSN_180FCA720
            endif

		    if ( == 1)
                goto INSN_180FCA6EA
            endif
		    System.Int32 1 = 1

		    System.Boolean boolean4 = local48.HasTutorialQuest(1) //(TutorialObjectiveType tutorialQuestType)

		    if (boolean4 != False)
                goto INSN_180FCA6EA
            endif
		    ulong local55 = 0
		    System.Int32 1 = 1

		    local48.AddTutorialQuest(1, local55) //(TutorialObjectiveType tutorialQuestType, Boolean instaActivate)

		    INSN_180FCA6EA:

		    if ( != 1)
                goto INSN_180FCA720
            endif

		    System.Boolean isInputPressed = local48.IsInputPressed()

		    if (isInputPressed == False)
                goto INSN_180FCA720
            endif
		    System.Int32 1 = 1

		    TutorialUtilities.CompleteTutorialObjective(1) //(TutorialObjectiveType tutorialObjective)

		    INSN_180FCA720:
		    ulong local60 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient2 = clientSettings2.GameClient

		    if (gameClient2 != 0)
                goto INSN_180FCAB38
            endif

		    if (gameClient2.ServerName == 2)
                goto INSN_180FCA9A9
            endif
		    System.Int32 2 = 2

		    System.Boolean boolean5 = gameClient2.HasTutorialQuest(2) //(TutorialObjectiveType tutorialQuestType)

		    if (boolean5 != False)
                goto INSN_180FCA9A9
            endif
		    ulong local66 = 0

		    ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient3 = clientSettings3.GameClient

		    if (gameClient3 == 0)
                goto INSN_180FCA9A9
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()
		    ulong local74 = 0

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean6 = .MoveNext()

		    if (boolean6 == False)
                goto INSN_180FCA907
            endif

		    T current = .Current
		      = .

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean7 = .HasComponent<Unity.Entities.DestroyTag>()

		    if (boolean7 == False)
                goto INSN_180FCA8C6
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean8 = .HasComponent<Unity.Entities.Disabled>()

		    if (boolean8 != False)
                goto INSN_180FCA820
            endif

		    INSN_180FCA8C6:

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean9 = .HasComponent<ProjectM.SpawnSleepingBuff>()

		    if (boolean9 == False)
                goto INSN_180FCA820
            endif
		    System.Int64 local88 = 1

		    INSN_180FCA907:
		    local40 += 1

		    .Dispose()

		    if (constant124 != 0)
                goto INSN_180FCC419
            endif

		    if (local40 == 0)
                goto INSN_180FCA988
            endif
		    System.Int32 local90 = local40 - 1

		    INSN_180FCA988:

		    if (local88 != 0)
                goto INSN_180FCA9A9
            endif
		    ulong local92 = 0
		    System.Int32 2 = 2

		    local90.AddTutorialQuest(2, local92) //(TutorialObjectiveType tutorialQuestType, Boolean instaActivate)

		    INSN_180FCA9A9:

		    if ( != 2)
                goto INSN_180FCAB38
            endif

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    ProjectM.EntityInput componentData = .GetComponentData<ProjectM.EntityInput>()

		    if ( != 2)
                goto INSN_180FCAB2E
            endif

		    if ( == 2)
                goto INSN_180FCAB38
            endif

		    INSN_180FCAB2E:
		    System.Int32 2 = 2

		    TutorialUtilities.CompleteTutorialObjective(2) //(TutorialObjectiveType tutorialObjective)

		    INSN_180FCAB38:
		    ulong local117 = 0

		    ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient4 = clientSettings4.GameClient

		    if (gameClient4 != 0)
                goto INSN_180FCADC5
            endif

		    if (gameClient4.ServerName == 4)
                goto INSN_180FCABCF
            endif
		    System.Int32 4 = 4

		    System.Boolean boolean10 = gameClient4.HasTutorialQuest(4) //(TutorialObjectiveType tutorialQuestType)

		    if (boolean10 != False)
                goto INSN_180FCABCF
            endif
		    ulong local123 = 0

		    ProjectM.ClientSettings clientSettings5 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient5 = clientSettings5.GameClient
		    System.Int32 completedTutorials = gameClient5.CompletedTutorials

		    if (gameClient5 == 0)
                goto INSN_180FCABCF
            endif
		    ulong local128 = 0
		    System.Int32 4 = 4

		    gameClient5.AddTutorialQuest(4, local128) //(TutorialObjectiveType tutorialQuestType, Boolean instaActivate)

		    INSN_180FCABCF:

		    if ( != 4)
                goto INSN_180FCADC5
            endif

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = .GetBuffer<ProjectM.AttachedBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean11 = .MoveNext()

		    if (boolean11 == False)
                goto INSN_180FCAD51
            endif

		    T current2 = .Current
		      = .

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    System.Boolean boolean12 = .HasComponent<Unity.Entities.DestroyTag>()

		    if (boolean12 == False)
                goto INSN_180FCACF6
            endif

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    System.Boolean boolean13 = .HasComponent<Unity.Entities.Disabled>()

		    if (boolean13 != False)
                goto INSN_180FCAC50
            endif

		    INSN_180FCACF6:

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    System.Boolean boolean14 = .HasComponent<ProjectM.JumpFromCliffsTravelBuff>()

		    if (boolean14 == False)
                goto INSN_180FCAC50
            endif
		    System.Int32 4 = 4

		    TutorialUtilities.CompleteTutorialObjective(4) //(TutorialObjectiveType tutorialObjective)
		    local90 += 1

		    INSN_180FCAD51:
		    local90 += 1

		    .Dispose()

		    if (constant187 != 0)
                goto INSN_180FCC424
            endif

		    if (local90 == 0)
                goto INSN_180FCADC5
            endif
		    System.Int32 local149 = local90 - 1
		    local90 = local149
		    if ( == 0x574) local90 = local149

		    INSN_180FCADC5:
		    ulong local150 = 0

		    ProjectM.ClientSettings clientSettings6 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient6 = clientSettings6.GameClient

		    if (gameClient6 != 0)
                goto INSN_180FCB1D6
            endif

		    if (gameClient6.ServerName == 8)
                goto INSN_180FCAFDF
            endif
		    System.Int32 8 = 8

		    System.Boolean boolean15 = gameClient6.HasTutorialQuest(8) //(TutorialObjectiveType tutorialQuestType)

		    if (boolean15 != False)
                goto INSN_180FCAFDF
            endif
		    ulong local156 = 0

		    Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		      = component.

		    [instruction error - managed method being called is null]
		    ulong local160 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob2>(local160, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local90 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local160) //(IntPtr markerPtr)

		    if (constant210 != 0)
                goto INSN_180FCC46B
            endif

		    if (local90 == 0)
                goto INSN_180FCAFA1
            endif
		    System.Int32 local167 = local90 - 1
		    local90 = local167
		    if ( == 0x64F) local90 = local167

		    INSN_180FCAFA1:

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_180FCAFDF
            endif
		    ulong local170 = 0
		    System.Int32 8 = 8

		    .AddTutorialQuest(8, local170) //(TutorialObjectiveType tutorialQuestType, Boolean instaActivate)

		    INSN_180FCAFDF:

		    if ( != 8)
                goto INSN_180FCB1D6
            endif

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer3 = .GetBuffer<ProjectM.AttachedBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean16 = .MoveNext()

		    if (boolean16 == False)
                goto INSN_180FCB162
            endif

		    T current3 = .Current
		      = .

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    System.Boolean boolean17 = .HasComponent<Unity.Entities.DestroyTag>()

		    if (boolean17 == False)
                goto INSN_180FCB107
            endif

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    System.Boolean boolean18 = .HasComponent<Unity.Entities.Disabled>()

		    if (boolean18 != False)
                goto INSN_180FCB061
            endif

		    INSN_180FCB107:

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    System.Boolean boolean19 = .HasComponent<ProjectM.JumpFromCliffsTravelBuff>()

		    if (boolean19 == False)
                goto INSN_180FCB061
            endif
		    System.Int32 8 = 8

		    TutorialUtilities.CompleteTutorialObjective(8) //(TutorialObjectiveType tutorialObjective)
		    local90 += 1

		    INSN_180FCB162:
		    local90 += 1

		    .Dispose()

		    if (constant247 != 0)
                goto INSN_180FCC482
            endif

		    if (local90 == 0)
                goto INSN_180FCB1D6
            endif
		    System.Int32 local191 = local90 - 1
		    local90 = local191
		    if ( == 0x776) local90 = local191

		    INSN_180FCB1D6:
		    ulong local192 = 0

		    ProjectM.ClientSettings clientSettings7 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient7 = clientSettings7.GameClient

		    if (gameClient7 != 0)
                goto INSN_180FCB427
            endif

		    if (gameClient7.ServerName == 16)
                goto INSN_180FCB3F0
            endif
		    System.Int32 16 = 16

		    System.Boolean boolean20 = gameClient7.HasTutorialQuest(16) //(TutorialObjectiveType tutorialQuestType)

		    if (boolean20 != False)
                goto INSN_180FCB3F0
            endif
		    ulong local198 = 0

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    [instruction error - managed method being called is null]
		    ulong local202 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3>(local202, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local90 += 1



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void .ctor()
		this._UsedCameraTimer = 1800

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void <OnUpdate>b__13_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvasBase)
		UnityEngine.RectTransform hUDTutorialParent = canvasBase.HUDTutorialParent
		ProjectM.UI.TutorialParent tutorialParent = canvasBase.TutorialParent

		ProjectM.UI.TutorialParent tutorialParent2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.TutorialParent>(tutorialParent, hUDTutorialParent) //(T prefab, RectTransform anchor)
		this._TutorialParent = tutorialParent2
		ProjectM.UI.TutorialParent _TutorialParent = this._TutorialParent

		_TutorialParent.Initialized()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ProjectM.UI.TutorialParent _TutorialParent2 = this._TutorialParent

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.AddComponentObject(entity, _TutorialParent2) //(Entity entity, Object componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	System.Void <OnUpdate>b__13_1(Unity.Entities.Entity menuEntity, ProjectM.UI.InventorySubMenu menu)
		UnityEngine.GameObject tutorialHelper_Crafting = menu.TutorialHelper_Crafting
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tutorialHelper_Crafting, local5) //(Object x, Object y)

		if (boolean != False)
		    this._InventorySubMenu = menu
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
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
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant39 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant38

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.InventorySubMenu>()
		local15[0] = componentType2
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local20 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local20, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant64 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant64' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local24 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local24[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local27[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TutorialPointPosition>()
		local27[1] = componentType4
		entityQueryDesc3.All = local27

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant85
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local33 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local33, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant91 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant91' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local37[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local40[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TutorialPointPosition>()
		local40[1] = componentType6
		entityQueryDesc4.All = local40

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob3_entityQuery = constant112
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local46 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local46, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local47 = 0
		ulong local48 = 0
		System.Int32 constant118 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant118' (constant value of type System.UInt16)}, local47, local48) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		Unity.Entities.ComponentType[] local50 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local50[0] = componentType7

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_0 = constant125
		Unity.Entities.ComponentType[] local53 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local53[0] = componentType8

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_1 = constant133
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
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

	Declaring Type: TutorialSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.InventorySubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TutorialPointPosition>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TutorialPointPosition>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


