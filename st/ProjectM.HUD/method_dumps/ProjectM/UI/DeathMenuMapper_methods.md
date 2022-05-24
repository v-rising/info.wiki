Type: DeathMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0

		System.Boolean isInputUp = inputState.IsInputUp(0x40000000) //(InputFlag flag)

		if (isInputUp != False)
		    System.Int32 9 = 9

		    ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		endif
        

		if (this._CanRespawn == False)
            goto INSN_181421F60
        endif

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.ChatInputFocused>()

		if (boolean != False)
            goto INSN_181421F60
        endif

		System.Boolean isInputUp2 = inputState.IsInputUp(0x800000000000) //(InputFlag flag)

		if (isInputUp2 == False)
            goto INSN_181421F60
        endif

		System.Boolean boolean2 = this.HasSpawnPoints()

		if (boolean2 != False)
            goto INSN_181421EEB
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CharacterRespawnEvent>()
		return

		INSN_181421EEB:

		..ctor()

		Unity.Entities.World world = .World

		ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.MapMenu/InitData>(world, 5, local2) //(World clientWorld, HUDMenuType menu, Nullable`1 initData)

		INSN_181421F60:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void SendSpawnEvent(System.Int32 selectionIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local4 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CharacterRespawnEvent>(entityManager, local4) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.UIDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem2
		ulong local7 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerSettings = constant22

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant25

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant28

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant32

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		this._ValueKeyValue = constant36
		System.String format = localizedKeyValue.IntValue.Format
		this._ValueKeyValue = format
		System.String format2 = localizedKeyValue.FloatValue.Format
		this._ValueKeyValue = format2
		System.Type _ValueType = localizedKeyValue._ValueType
		this._ValueKeyValue = _ValueType

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		this._ButtonKeyValue = constant41
		System.String format3 = localizedKeyValue2.IntValue.Format
		this._ButtonKeyValue = format3
		System.String format4 = localizedKeyValue2.FloatValue.Format
		this._ButtonKeyValue = format4
		System.Type _ValueType2 = localizedKeyValue2._ValueType
		this._ButtonKeyValue = _ValueType2
		this._ShowSpawnPopup = False

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		Unity.Entities.EntityQuery _RequiredQuery = this._RequiredQuery

		base.RequireForUpdate(_RequiredQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 506) //(IInputContext inputContext, World contextOwner, Int32 order)

		System.Boolean boolean = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(DeathMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant14 == 0)
		    . = 0
		    . = 0
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Boolean HasSpawnPoints()
		ulong local3 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		System.Boolean boolean = ProjectM.MapUtils.TryGetLocalPlayerData()
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean allWaypointsUnlocked = smart.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = smart.EveryoneIsAdmin
		System.Boolean _Initialized = smart._Initialized
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()

		System.Boolean boolean2 = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HasSpawnPoints_LambdaJob0_entityQuery = this.<>HasSpawnPoints_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HasSpawnPoints_LambdaJob0_profilerMarker = this.<>HasSpawnPoints_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant28 == 0)

		    .WriteToDisplayClass()
		    System.Boolean local33 =  > 0
		    return local33
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _ServerSettings = this._ServerSettings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local13 = 0x38000000
		local13 += constant27
		System.Single local16 = local15 * 100
		local13 += constant30

		System.Boolean boolean2 = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		ulong local23 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateDeathMenu_entityQuery = this.<>UpdateDeathMenu_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateDeathMenu_profilerMarker = this.<>UpdateDeathMenu_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu>(local23, <>UpdateDeathMenu_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local30 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local23) //(IntPtr markerPtr)

		if (<>UpdateDeathMenu_entityQuery != 0)
            goto INSN_181423EFE
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_181423ECC
        endif
		System.Int64 local36 = 2
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathPvPTimer>()
		local37[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local37[1] = componentType2

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType local43 = local37[0]

		Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		if (nativeArray <= 0)
            goto INSN_181423D51
        endif

		[instruction error - managed method being called is null]

		if (local46 != 0)
            goto INSN_181423D4E
        endif
		local30 += 1
		local30 += 24

		INSN_181423D4E:
		System.Int64 local49 = 1

		INSN_181423D51:
		throw new System.MissingMethodException()
		ulong local51 = 0

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		  = local49.
		  = local49.

		.Set(local51) //(LocalizationKey localizationKey)
		  = local49.

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue.IntValue.Format
		System.String format2 = localizedKeyValue.FloatValue.Format
		System.Type _ValueType = localizedKeyValue._ValueType

		local43.SetKeyValue()
		  = local43.

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		System.String format3 = localizedKeyValue2.IntValue.Format
		System.String format4 = localizedKeyValue2.FloatValue.Format
		System.Type _ValueType2 = localizedKeyValue2._ValueType

		local43.SetKeyValue()

		INSN_181423ECC:
		return
		throw new System.NullReferenceException()

		INSN_181423EFE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void NeedToDoThisBecauseOtherwiseWeGetInvalidILCodeException(Unity.Entities.EntityManager entityManager, ProjectM.UI.DeathMenu deathMenu, System.Double serverTime)
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ulong local5 = 0
		ulong local6 = 0
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		System.Boolean boolean = .Exists(controlledEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.HUDElementType hideHUDElements = deathMenu.HideHUDElements

		        ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Dead>()

		        if (boolean3 != False)
		            StunShared.UI.UI_Cache`1<SpawnPointSelectionEntry> _ButtonCache = deathMenu._ButtonCache

		            _ButtonCache.StartUpdate()

		            System.Boolean boolean4 = _ButtonCache.HasComponent<ProjectM.RespawnPointOwnerBuffer>()

		            if (boolean4 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> buffer = .GetBuffer<ProjectM.RespawnPointOwnerBuffer>()

		                System.Int32 length = .Length

		                if (length > 0)

		                    ProjectM.RespawnPointOwnerBuffer respawnPointOwnerBuffer = .ElementAt(local6) //(Int32 index)
		                      = respawnPointOwnerBuffer.

		                    System.Boolean boolean5 = .TryGetSyncedEntity(local6) //(Entity& entity)

		                    if (boolean5 != False)

		                        System.Boolean boolean6 = .HasComponent<ProjectM.EditableTileModel>(local6) //(Entity entity)

		                        if (boolean6 != False)

		                            ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>(local6) //(Entity entity)
		                            System.Boolean canRepair = componentData.CanRepair

		                            if (canRepair != False)
                                        goto INSN_181422749
                                    endif
		                        endif
                                

		                        ProjectM.BlueprintData componentData2 = .GetComponentData<ProjectM.BlueprintData>(local6) //(Entity entity)
		                        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                        ProjectM.SequenceGUID dismantledSequence = componentData2.DismantledSequence
		                        ulong local31 = 0

		                        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		                        System.Boolean boolean7 = .TryGet<ProjectM.ManagedBlueprintData>(local31, local6) //(PrefabGUID prefabGUID, T& component)

		                        if (boolean7 == False)
                                    goto INSN_181422749
                                endif
		                        ProjectM.UI.DeathMenuMapper/<>c__DisplayClass22_0 enumeratorInstance = new ProjectM.UI.DeathMenuMapper/<>c__DisplayClass22_0()

		                        enumeratorInstance..ctor()
		                        enumeratorInstance.<>4__this = this
		                        StunShared.UI.UI_Cache`1<SpawnPointSelectionEntry> _ButtonCache2 = deathMenu._ButtonCache
		                        ulong local37 = 0

		                        System.Boolean element = _ButtonCache2.GetElement(local6, local37) //(T& element, Int32 index)
		                          = local6.
		                          = local6.

		                        local6.Set()
		                          = local6.
		                          = local6.

		                        local6.RemoveAllListeners()
		                        enumeratorInstance.selectionIndex = local6
		                          = local6.
		                          = local6.
		                        UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		                        unityAction..ctor(enumeratorInstance, {'<NeedToDoThisBecauseOtherwiseWeGetInvalidILCodeException>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                        unityAction.AddListener(unityAction) //(UnityAction call)
		                    endif
                            
		                    local6 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                StunShared.UI.UI_Cache`1<SpawnPointSelectionEntry> _ButtonCache3 = deathMenu._ButtonCache

		                _ButtonCache3.EndUpdate()
		                UnityEngine.RectTransform spawnSelectionPopupNode = deathMenu.SpawnSelectionPopupNode

		                [instruction error - managed method being called is null]

		                System.Boolean boolean8 = spawnSelectionPopupNode.HasComponent<ProjectM.RespawnCharacter>(controlledEntity) //(Entity entity)

		                if (boolean8 == False)
                            goto INSN_181422D95
                        endif

		                ProjectM.RespawnCharacter componentData3 = spawnSelectionPopupNode.GetComponentData<ProjectM.RespawnCharacter>(controlledEntity) //(Entity entity)
		                StunShared.UI.Motion2DInOut motion = deathMenu.Motion
		                System.Boolean local55 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xF4}" == 0

		                StunShared.UI.Evaluateable/State state = motion.Evaluate(local55) //(Boolean show)
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		                ulong local59 = 0

		                System.Boolean boolean9 = ProjectM.BuffUtility.TryGetBuff()

		                if (boolean9 == False)
                            goto INSN_181422A43
                        endif

		                System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.DeathPvPTimer>()

		                if (boolean10 == False)
                            goto INSN_181422A43
                        endif

		                System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buff>()

		                if (boolean11 == False)
                            goto INSN_181422A43
                        endif
		                SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _ServerSettings = this._ServerSettings

		                ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		                System.Int64 local69 = 0x38000000
		                local69 += TryGetComponentData
		                  = local6 * .

		                if (serverGameBalanceSettings <= 1)
                            goto INSN_181422A41
                        endif

		                if (serverGameBalanceSettings <= 1)
                            goto INSN_181422A41
                        endif
		                local69 += TryGetComponentData
		                  =  * .

		                while (TryGetComponentData == 0)
		                endwhile
                        
		                goto INSN_181422A10
                        
		                ulong local71 = 0

		                INSN_181422A43:

		                [instruction error - managed method being called is null]

		                if (TryGetComponentData != 0)
                            goto INSN_181422A66
                        endif

		                INSN_181422A66:
		                UnityEngine.UI.Image image_RespawnProgress = deathMenu.Image_RespawnProgress

		                image_RespawnProgress.fillAmount = 1
		                LocalizedText subHeader = deathMenu.SubHeader
		                System.Boolean local76 = local69 != 0

		                StunShared.UI.UIHelper.SetActive<LocalizedText>(subHeader, local76) //(T behaviour, Boolean isActive)

		                if (local69 == 0)
                            goto INSN_181422BDD
                        endif

		                System.DateTime dateTime = System.DateTime.FromBinary(local69) //(Int64 dateData)

		                System.DateTime dateTime2 = local69.ToLocalTime()
		                System.Int64 local81 = 2
		                LocalizedText subHeader2 = deathMenu.SubHeader
		                StunLocalization.LocalizationKey lKey_SourceDeathTime = deathMenu.LKey_SourceDeathTime
		                StunLocalization.LocalizedKeyValue[] local84 = new StunLocalization.LocalizedKeyValue[2]

		                StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                local84[0] = constant123
		                local84[0] = local88
		                local84[0] = local89
		                local84[0] = local90

		                System.String string = .ToString("dddd, dd MMMM yyyy HH:mm:ss") //(String format)

		                StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		                local84[8] = constant128
		                local84[8] = local96
		                local84[8] = local97
		                local84[8] = local98

		                subHeader2.Set(lKey_SourceDeathTime, local84) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		                INSN_181422BDD:
		                this._CanRespawn = lKey_SourceDeathTime
		                LocalizedText respawnTimer = deathMenu.RespawnTimer

		                StunShared.UI.UIHelper.SetActive<LocalizedText>()

		                if (this._CanRespawn == False)
                            goto INSN_181422C12
                        endif
		                System.Boolean local101 = this._ShowSpawnPopup == False

		                INSN_181422C12:
		                LocalizedText canRespawn = deathMenu.CanRespawn

		                StunShared.UI.UIHelper.SetActive<LocalizedText>(canRespawn, local101) //(T behaviour, Boolean isActive)

		                if (this._CanRespawn == False)
                            goto INSN_181422CFE
                        endif
		                ProjectM.InputSystem _InputSystem = this._InputSystem

		                _InputSystem.GetKeyInputMap()

		                System.Boolean boolean12 = .UpdateValue<System.String>()

		                System.Boolean boolean13 = .Set()
		                LocalizedText canRespawn2 = deathMenu.CanRespawn

		                INSN_181422CFE:

		                System.Boolean boolean14 = .UpdateValue(local6) //(Single newValue)

		                System.Boolean boolean15 = .Set()
		                LocalizedText respawnTimer2 = deathMenu.RespawnTimer

		                respawnTimer2.Set()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void <OnStartRunning>b__18_0(Unity.Entities.Entity entity, ProjectM.UI.DeathMenu menu)
		UnityEngine.GameObject root = menu.Root

		UnityEngine.GameObject gameObject = root.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		this._Menu = menu
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.DeathMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local17[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local17[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnLocationSelector>()
		local17[2] = componentType4
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>HasSpawnPoints_LambdaJob0_entityQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant73 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HasSpawnPoints_LambdaJob0", {'constant73' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HasSpawnPoints_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local28 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local28[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.DeathMenu>()
		local31[0] = componentType5
		entityQueryDesc3.All = local31

		[instruction error - managed method being called is null]
		this.<>UpdateDeathMenu_entityQuery = constant94
		this._RequiredQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local36 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local36, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local37 = 0
		ulong local38 = 0
		System.Int32 constant101 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateDeathMenu", {'constant101' (constant value of type System.UInt16)}, local37, local38) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateDeathMenu_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.DeathMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHasSpawnPoints_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnLocationSelector>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateDeathMenu_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.DeathMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


