Type: ServantCoffinstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServantCoffinstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant25

		base.RequireForUpdate()

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		ulong local15 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem2 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.UI.UIDataSystem existingSystem3 = world4.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServantPerkCollectionAccessor = constant42

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant45

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServantMissionSettingsAccessor = constant50
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_18169B2BB
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_18169B2BB:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		this._InitializedName = local1
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 513) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(ServantCoffinstationSubMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantCoffinstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ServantCoffinstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local15 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant20 == 0)
		      = local15.

		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup servantCoffinstationSubMenu_ChangeNamePopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup>(local8, local15) //(T prefab, RectTransform anchor)
		      = servantCoffinstationSubMenu_ChangeNamePopup.
		      = servantCoffinstationSubMenu_ChangeNamePopup.
		      = servantCoffinstationSubMenu_ChangeNamePopup.

		    ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup servantCoffinstationSubMenu_TerminatePopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup>()
		      = servantCoffinstationSubMenu_TerminatePopup.
		      = servantCoffinstationSubMenu_TerminatePopup.
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor()

		    unityAction.AddListener(unityAction) //(UnityAction call)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup>()

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup>()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void SetRandomServantName()
		ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		TMPro.TMP_InputField nameServant_InputField = _Menu.NameServant_InputField
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		ProjectM.GenderType _ServantGender = this._ServantGender

		System.String randomServantName = _ChangeNamePopup.GetRandomServantName(_ServantGender) //(GenderType genderType)

		nameServant_InputField.text = randomServantName
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ChangeNamePopup, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup2 = this._ChangeNamePopup

		    UnityEngine.GameObject gameObject = _ChangeNamePopup2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup _TerminatePopup = this._TerminatePopup
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_TerminatePopup, local13) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181696282
        endif
		ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup _TerminatePopup2 = this._TerminatePopup

		UnityEngine.GameObject gameObject2 = _TerminatePopup2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_181696282:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleActionBoxButtonClicked()
		System.Int32 120 = 120
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass24_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		System.Boolean boolean = this.TryGetStation()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _MenuEntity = this._MenuEntity

		    ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)
		    enumeratorInstance.targetWorkstationEntity = componentData

		    if ( == 3)
                goto INSN_181694F30
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity targetWorkstationEntity = enumeratorInstance.targetWorkstationEntity

		    ProjectM.EventHelper.TrySendInsertEvent(entityManager2, targetWorkstationEntity) //(EntityManager entityManager, Entity target)
		endif
        
		return

		INSN_181694F30:
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleActionBoxButtonClicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.Show(action) //(Action confirmAction)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleLargeButtonClicked()
		System.Int32 120 = 120
		ulong local2 = 0

		System.Boolean boolean = this.TryGetStation()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _MenuEntity = this._MenuEntity

		    ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)

		    if (constant13 != 4)

		        if (constant13 == 5)
		            ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		            TMPro.TMP_InputField nameServant_InputField = _Menu.NameServant_InputField
		            System.String m_Text = nameServant_InputField.m_Text
		            System.Int32 2 = 2

		            System.Boolean boolean2 = Project.Shared.ValidNameChecker.TryStripRegexPattern(m_Text, "[
                    	]+", 2) //(String& input, String regexPattern, RegexOptions options)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.EventHelper.TrySendChangeServantNameEvent()

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.EventHelper.TrySendWakeUpEvent()

		            Unity.Entities.World world = base.World

		            ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)
		            return
		        endif
                

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.EventHelper.TrySendFinishConvertEvent()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleSmallButton0Clicked()
		System.Int32 120 = 120

		System.Boolean boolean = this.TryGetStation()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _MenuEntity = this._MenuEntity

		    ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    if ( != 8)

		        ProjectM.EventHelper.TrySendSummonServantEvent()
		        return
		    endif
            

		    ProjectM.EventHelper.TrySendReviveEvent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleSmallButton1Clicked()
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass27_0 enumeratorInstance = new ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass27_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)
		enumeratorInstance.targetWorkstationEntity = componentData
		ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup _TerminatePopup = this._TerminatePopup
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleSmallButton1Clicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_TerminatePopup.Show(action) //(Action confirmAction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleEditNameClicked()
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass28_0 enumeratorInstance = new ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass28_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)
		enumeratorInstance.targetWorkstationEntity = componentData
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleEditNameClicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_ChangeNamePopup.Show(action) //(Action confirmAction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 120 = 120
		ulong local3 = 0
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasSingleton()

		        if (boolean3 != False)
		            ulong local14 = 0

		            System.Boolean boolean4 = base.HasSingleton<ProjectM.Network.LocalUser>()

		            if (boolean4 != False)

		                Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		                System.Int32 version = componentData.PreviouslyControlled.Version

		                System.Boolean boolean5 = .TryGetSyncedEntity(local1) //(Entity& entity)

		                if (boolean5 == False)
                            goto INSN_18169A16C
                        endif

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean6 = .Exists(local1) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_18169A16C
                        endif

		                System.Boolean boolean7 = this.TryGetStation()

		                if (boolean7 == False)
                            goto INSN_18169A16C
                        endif
		                ulong local31 = 0

		                Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		                this._Random = random

		                Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		                this._ServantPerkCollectionEntity = singletonEntity2

		                T singleton = .GetSingleton()

		                T singleton2 = .GetSingleton()
		                  = .
		                  = .
		                  = .
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		                System.Boolean boolean8 = .TryGetValue()

		                System.Boolean boolean9 = .TryGetValue()
		                ulong local42 = 0

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean10 = .HasComponent<ProjectM.FollowerBuffer>(local1) //(Entity entity)

		                if (boolean10 != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> buffer = .GetBuffer<ProjectM.FollowerBuffer>()

		                    System.Int32 length = .Length

		                    if (length != 0)

		                        T item = .Item
		                          = .
		                    else
		                        ulong local55 = 0
		                        System.Boolean local56 =  > local1
		                    endif
                            

		                    System.Boolean isConnectedServantOnMission = this.IsConnectedServantOnMission()

		                    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		                    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		                    System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		                    System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		                    System.Boolean allWaypointsUnlocked2 = syncedServerDebugSettings.AllWaypointsUnlocked
		                    System.Boolean everyoneIsAdmin2 = syncedServerDebugSettings.EveryoneIsAdmin

		                    if (everyoneIsAdmin2 == False)
                                goto INSN_181696C19
                            endif

		                    INSN_181696C19:

		                    Unity.Entities.Entity targetWorkstationEntity = this.GetTargetWorkstationEntity()
		                    ulong local69 = 0
		                    System.Int32 96 = 96

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager5, targetWorkstationEntity, local69) //(EntityManager entityManager, Entity entity, T& component)

		                    if (boolean11 == False)
                                goto INSN_181696D68
                            endif

		                    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		                    ulong local76 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (syncedEntityOrNull != 0)
                                goto INSN_181696D68
                            endif

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    ProjectM.Pylonstation componentData2 = .GetComponentData<ProjectM.Pylonstation>()
		                    System.Int32 pylonCount = componentData2.PylonCount
		                    System.Int32 minutesRemaining = componentData2.MinutesRemaining
		                    System.Int32 slotsPerLevel = componentData2.SlotsPerLevel
		                      = componentData2.
		                    ProjectM.SequenceGUID levelUpGuid = componentData2.LevelUpGuid

		                    System.Boolean isProcessing = .IsProcessing

		                    INSN_181696D68:
		                    ulong local88 = 0

		                    if (boolean8 == False)
                                goto INSN_181696E23
                            endif

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                    System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantTypeData>(entityManager7, local1, local1) //(EntityManager entityManager, Entity entity, T& component)

		                    if (boolean12 == False)
                                goto INSN_181696E23
                            endif
		                    this._ServantGender = local1

		                    if (this._InitializedName != local1)
                                goto INSN_181696E23
                            endif
		                    this._InitializedName = True
		                    ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		                    TMPro.TMP_InputField nameServant_InputField = _Menu.NameServant_InputField
		                    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup

		                    System.String randomServantName = _ChangeNamePopup.GetRandomServantName(local1) //(GenderType genderType)

		                    nameServant_InputField.text = randomServantName

		                    INSN_181696E23:
		                    TMPro.TMP_InputField/TextSelectionEvent m_OnEndTextSelection = nameServant_InputField.m_OnEndTextSelection

		                    [instruction error - managed method being called is null]
		                      = randomServantName.

		                    if (local1 != 0)
                                goto INSN_181696E94
                            endif
		                    System.Boolean local101 =  == local1

		                    INSN_181696E94:

		                    [instruction error - managed method being called is null]
		                      = m_OnEndTextSelection.

		                    UnityEngine.GameObject gameObject = m_OnEndTextSelection.gameObject

		                    StunShared.UI.UIHelper.SetActive(gameObject, local88) //(GameObject gameObject, Boolean isActive)

		                    if (local88 == 0)
                                goto INSN_181696FF7
                            endif
		                      = gameObject.

		                    if ( != 8)
                                goto INSN_181696F10
                            endif
		                      = gameObject.

		                    INSN_181696F10:

		                    UnityEngine.Color white = UnityEngine.Color.white

		                    System.Int32 int32 = local88.CompareTo()

		                    ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>(local1) //(Entity entity)
		                    System.Int32 local111 = component.GuidHash
		                    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		                    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		                    System.Boolean boolean13 = .TryGet<ProjectM.Portrait.ServantPortraitData>()

		                    if (boolean13 != False)
                                goto INSN_181697020
                            endif
		                      = boolean13.
		                    ulong local117 = 0

		                    .sprite = local117

		                    INSN_181696FF7:
		                    System.Int64 local118 = 2
		                    ProjectM.ServantCoffinState[] local119 = new ProjectM.ServantCoffinState[2]

		                    INSN_181697020:
		                    ProjectM.ServantCoffinState local120 = local119[13]

		                    if ( <= 4)
                                goto INSN_181697051
                            endif
		                      = local1.

		                    INSN_181697051:
		                      = local1.
		                    ulong local121 = 0
		                    local1. = 3
		                      = local121.

		                    if (local1 < local118)

		                        if (constant184 != )
		                            local1 += 1
		                        endwhile
                                
		                        goto INSN_1816970A5
                                
		                    else
		                        ulong local123 = 0
		                    endif
                            
		                      = local1.

		                    [instruction error - managed method being called is null]

		                    if (local123 == 0)
                                goto INSN_1816971E0
                            endif

		                    if (local1 == 0)
                                goto INSN_1816970E9
                            endif
		                    System.Boolean local125 = constant187 == 0

		                    INSN_1816970E9:
		                      = local1.

		                    if (constant187 != 3)
                                goto INSN_181697113
                            endif
		                      = local1.

		                    INSN_181697113:
		                      = local1.

		                    .Set()

		                    if (local125 != False)
                                goto INSN_181697413
                            endif

		                    if ( == 3)
                                goto INSN_181697394
                            endif
		                      = local1.
		                      = local1.

		                    .Set()

		                    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>()
		                    ulong local132 = 0

		                    .interactable = local132

		                    INSN_1816971E0:
		                    System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas = this._BonusDatas

		                    _BonusDatas.Clear()

		                    Unity.Entities.Entity targetWorkstationEntity2 = this.GetTargetWorkstationEntity()

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>()
		                    ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer2 = .GetBuffer<ProjectM.StationBonusBuffer>()

		                    System.Int32 length2 = .Length

		                    if (length2 <= 0)
                                goto INSN_181697881
                            endif

		                    ProjectM.StationBonusBuffer item2 = .Item
		                    ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = _GameDataSystem2.<StationBonusLookupMap>k__BackingField
		                    ProjectM.PrefabGUID local148 = item2.StationBonusGuid

		                    System.Boolean boolean14 = .TryGetValue(local148, local3) //(TKey key, TValue& item)

		                    if (boolean14 == False)
                                goto INSN_18169785C
                            endif
		                    ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		                    ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem3.ManagedDataRegistry

		                    System.Boolean boolean15 = .TryGet<ProjectM.ManagedStationBonusData>(local3, local1) //(PrefabGUID prefabGUID, T& component)

		                    if (boolean15 == False)
                                goto INSN_18169785C
                            endif

		                    if (local3 == 0)
                                goto INSN_18169761E
                            endif

		                    if (local3 == 0)
                                goto INSN_181697615
                            endif

		                    if (local3 != 1)
                                goto INSN_181697625
                            endif

		                    INSN_181697394:
		                      = boolean15.
		                      = boolean15.

		                    local3.Set()
		                    ulong local156 = 0
		                      = local3.

		                    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>(local3, local156) //(T behaviour, Boolean isActive)
		                      = local3.

		                    INSN_181697413:

		                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                    System.Boolean boolean16 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantConvertable>(entityManager10, local55, local1) //(EntityManager entityManager, Entity entity, T& component)

		                    if (boolean16 == False)
                                goto INSN_18169758E
                            endif

		                    System.Boolean boolean17 = .TryGetValue(local1, local1) //(TKey key, TValue& item)

		                    if (boolean17 == False)
                                goto INSN_18169758E
                            endif

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer3 = .GetBuffer<ProjectM.ServantConvertRequirement>()

		                    if ( != local1)
                                goto INSN_18169754D
                            endif

		                    System.Boolean isEmpty = .IsEmpty

		                    if (isEmpty != False)
                                goto INSN_18169754D
                            endif
		                    ulong local166 = 0

		                    ProjectM.ServantConvertRequirement item3 = .Item
		                    ProjectM.PrefabGUID local169 = item3.Item

		                    System.Boolean boolean18 = this.UpdateCost()

		                    INSN_18169754D:
		                      = this.

		                    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>()
		                      = boolean18.

		                    INSN_18169758E:
		                      = this.

		                    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>()
		                      = this.
		                    System.Int64 local174 = 1

		                    this.interactable = local174
		                      = boolean18.
		                      = boolean18.

		                    base.Set()

		                    INSN_181697615:

		                    INSN_18169761E:

		                    INSN_181697625:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean HasFueledCastleHeartConnection(Unity.Entities.Entity coffinEntity)
		ulong local2 = 0
		System.Int32 96 = 96

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, coffinEntity, local2) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local10 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Pylonstation componentData = .GetComponentData<ProjectM.Pylonstation>()
		        System.Int32 pylonCount = componentData.PylonCount
		        System.Int32 minutesRemaining = componentData.MinutesRemaining
		        System.Int32 slotsPerLevel = componentData.SlotsPerLevel
		          = componentData.
		        ProjectM.SequenceGUID levelUpGuid = componentData.LevelUpGuid

		        System.Boolean isProcessing = .IsProcessing
		        return isProcessing
		    endif
            
		    ulong local22 = 0
		    return local22



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean IsConnectedServantOnMission(ProjectM.ServantCoffinstation& station, ProjectM.ServantMissionSettingsSingleton& settings, System.Double& missionCompleteTime)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ActiveServantMission>()
		local6[0] = componentType

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local5 < )

		    Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> buffer = .GetBuffer<ProjectM.ActiveServantMission>()

		    System.Int32 length = .Length

		    if (local5 < length)

		        T item = .Item
		          = .
		          = .
		          = .
		        System.Int32 version = station.ConnectedServant._Entity.Version

		        System.Boolean boolean = ProjectM.ServantHelper/ActiveMissionExtensions.ContainsServant()

		        if (boolean == False)
		            local5 += 1
		        endif
                

		        [instruction error - managed method being called is null]
		    else
		        local5 += 1
		    endwhile
            
		    missionCompleteTime.m_value = local5
		    ulong local25 = 0
		endif
        
		throw new System.MissingMethodException()

		if (local26 != 0)
            goto INSN_181695892
        endif
		return local25
		throw new System.NullReferenceException()

		INSN_181695892:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void SetBasicPerkInfo(ProjectM.ManagedPerkData& perk, System.Boolean hasData, ProjectM.UI.ServantCoffinstationSubMenu/BasicPerkInfo info)

		if (hasData == False)
		    LocalizedText text = info.Text

		    text.ForceSet("Unknown") //(String text)
		    UnityEngine.UI.Image icon = info.Icon
		    ulong local8 = 0

		    icon.sprite = local8
		    //UNKNOWN CLASS OFFSET READ HERE
		    info.ID = constant9
		    return
		endif
        
		LocalizedText text2 = info.Text
		//UNKNOWN CLASS OFFSET READ HERE

		text2.Set()
		UnityEngine.UI.Image icon2 = info.Icon
		//UNKNOWN CLASS OFFSET READ HERE
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetUnitName(Unity.Entities.Entity unit, StunLocalization.LocalizationKey& result)

		if (constant1 == 0)
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		if (boolean == False)
            goto INSN_18169B67A
        endif
		result.Key = 0

		INSN_18169B67A:
		ulong local7 = 0
		result.Key = local7
		result. = local7
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetManagedUnitBloodTypeData(Unity.Entities.Entity unit, ProjectM.UI.ManagedUnitBloodTypeData& result)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodConsumeSource>(entityManager, unit, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		    System.Boolean boolean2 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local3, local3) //(PrefabGUID prefabGUID, T& component)

		    if (boolean2 != False)
		        result. = local3
		        return True
		    endif
            
		    ulong local12 = 0
		    return local12
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryFindFactionPerk(Unity.Entities.Entity unitEntity, ProjectM.ManagedPerkData& result, StunLocalization.LocalizationKey& factionName, Unity.Entities.Entity& factionPerkEntity)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.FactionReference component = .GetComponent<ProjectM.FactionReference>()
		  = component.
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		[instruction error - managed method being called is null]

		Unity.Entities.Entity item = .Item

		ProjectM.Faction component2 = base.GetComponent<ProjectM.Faction>(item) //(Entity entity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantFactionPerkElement> buffer = .GetBuffer<ProjectM.ServantFactionPerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantFactionPerkElement current = .Current

		    ProjectM.FactionBlobAsset value = .Value
		    ProjectM.FactionEnum membership = value.Membership

		    if (membership != current)
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		        System.Boolean boolean2 = .TryGet<ProjectM.ManagedPerkData>()

		        if (boolean2 != False)
		            result. = local5

		            ProjectM.FactionBlobAsset value2 = .Value
		            factionName.Key = constant43
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = _PrefabCollectionSystem2._PrefabGuidToEntityMap
		            ulong local33 = 0

		            [instruction error - managed method being called is null]
		            ProjectM.FactionEnum local34 = current.Faction

		            ProjectM.PrefabGUID valueOrDefault = NativeHashMapExtensions.GetValueOrDefault<ProjectM.PrefabGUID, Unity.Entities.Entity>()
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant51 != 0)
                    goto INSN_18169B05A
                endif

		        if (local5 == 0)
                    goto INSN_18169B00E
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 279)
                    goto INSN_18169B00E
                endif
		        return local7

		        INSN_18169B00E:

		        ProjectM.FactionBlobAsset value3 = .Value
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18169B05A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryFindBloodTypePerk(Unity.Entities.Entity unitEntity, ProjectM.ManagedPerkData& result, Unity.Entities.Entity& bloodTypePerkEntity)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.BloodConsumeSource component = .GetComponent<ProjectM.BloodConsumeSource>()
		System.Boolean canBeConsumed = component.CanBeConsumed

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantBloodTypePerkElement> buffer = .GetBuffer<ProjectM.ServantBloodTypePerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantBloodTypePerkElement current = .Current
		    ProjectM.PrefabGUID local20 = current.BloodType

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		        System.Boolean boolean2 = .TryGet<ProjectM.ManagedPerkData>()

		        if (boolean2 != False)
		            result. = local5
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		            ulong local27 = 0

		            [instruction error - managed method being called is null]
		            ProjectM.PrefabGUID local28 = current.BloodType

		            ProjectM.PrefabGUID valueOrDefault = NativeHashMapExtensions.GetValueOrDefault<ProjectM.PrefabGUID, Unity.Entities.Entity>()
		            bloodTypePerkEntity.Index = valueOrDefault
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_18169AC4F
                endif

		        if (local5 == 0)
                    goto INSN_18169AC16
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 179)
                    goto INSN_18169AC16
                endif

		        INSN_18169AC16:
		        ulong local35 = 0
		        return local35
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18169AC4F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean UpdateCost(ProjectM.PrefabGUID item, System.Int32 amount, Unity.Entities.Entity localPlayer, ProjectM.UI.WorkstationRequirementEntry uiEntry)
		System.Int32 local5 = item.GuidHash
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		ulong local7 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedItemData>()

		if (boolean == False)
		else
		      = local7.

		    .sprite = local7
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()

		System.String string = .ToString()

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat(string, "/", string2) //(String str0, String str1, String str2)

		localPlayer.ForceSet(string3) //(String text)
		System.Boolean local24 = local7 <= 

		UnityEngine.Color green = UnityEngine.Color.green

		UnityEngine.Color red = UnityEngine.Color.red

		.SetColor()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>()
		return local24
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean UpdateConvertCost(Unity.Entities.Entity servantPrefab, Unity.Entities.Entity localPlayer, ProjectM.SyncedServerDebugSettings& serverDebugSettings)

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer = .GetBuffer<ProjectM.ServantConvertRequirement>()

		if (serverDebugSettings.BuildCostsDisabled == False)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ulong local7 = 0

		        ProjectM.ServantConvertRequirement item = .Item
		        ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		        ProjectM.UI.WorkstationRequirementEntry actionBox_Cost = _Menu.ActionBox_Cost
		        ProjectM.PrefabGUID local12 = item.Item

		        System.Boolean boolean = this.UpdateCost()
		        return boolean
		    endif
            
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu2 = this._Menu
		    ulong local15 = 0
		    ProjectM.UI.WorkstationRequirementEntry actionBox_Cost2 = _Menu2.ActionBox_Cost

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>(actionBox_Cost2, local15) //(T behaviour, Boolean isActive)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean UpdateReviveCost(Unity.Entities.Entity servantPrefab, Unity.Entities.Entity localPlayer, ProjectM.SyncedServerDebugSettings& serverDebugSettings)

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer = .GetBuffer<ProjectM.ServantConvertRequirement>()

		if (serverDebugSettings.BuildCostsDisabled == False)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)

		        ProjectM.ServantData component = .GetComponent<ProjectM.ServantData>()
		        ulong local8 = 0

		        ProjectM.ServantConvertRequirement item = .Item

		        System.Int32 int32 = UnityEngine.Mathf.FloorToInt()
		        ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		        ProjectM.UI.WorkstationRequirementEntry smallButton0_Cost = _Menu.SmallButton0_Cost
		        ProjectM.PrefabGUID local15 = item.Item

		        System.Boolean boolean = this.UpdateCost(local15, int32, localPlayer, smallButton0_Cost) //(PrefabGUID item, Int32 amount, Entity localPlayer, WorkstationRequirementEntry uiEntry)
		        return boolean
		    endif
            
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu2 = this._Menu
		    ulong local18 = 0
		    ProjectM.UI.WorkstationRequirementEntry smallButton0_Cost2 = _Menu2.SmallButton0_Cost

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.WorkstationRequirementEntry>(smallButton0_Cost2, local18) //(T behaviour, Boolean isActive)
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetFollower(Unity.Entities.Entity entity, Unity.Entities.Entity& result)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.FollowerBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> buffer = .GetBuffer<ProjectM.FollowerBuffer>()

		    System.Int32 length = .Length

		    if (length != 0)

		        T item = .Item
		          = .
		        result.Index = 0
		        return True
		    endif
            
		    ulong local14 = 0
		    result.Index = local14
		    return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean IsInAnyState(ProjectM.ServantCoffinstation& station, ProjectM.ServantCoffinState[] states)
		ulong local3 = 0
		System.Int32 length = states.Length

		while (local3 < length)
		    ProjectM.ServantCoffinState servantCoffinState = states[local3]

		    if (constant2 != servantCoffinState)
		        local3 += 1
		    endwhile
            
		    goto INSN_1816958D8
            
		    return True

		    INSN_1816958D8:
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetStation(ProjectM.ServantCoffinstation& result)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.ServantCoffinstation>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.ServantCoffinstation componentData2 = .GetComponentData<ProjectM.ServantCoffinstation>()
		    System.Byte byte0058 = componentData2.ServantName.bytes.byte0058
		    System.Double recuperateEndTime = componentData2.RecuperateEndTime
		    System.Single convertionProgress = componentData2.ConvertionProgress
		      = componentData2.
		    System.Byte byte0010 = componentData2.ServantName.bytes.offset0016.byte0010
		    System.Byte byte00102 = componentData2.ServantName.bytes.offset0032.byte0010
		    result.State = constant15
		    result.ConvertionProgress = convertionProgress
		    result. = 
		    result.ServantName.bytes.offset0016.byte0010 = byte0010
		    result.ServantName.bytes.offset0032.byte0010 = byte00102
		    result.ServantName.bytes.byte0058 = byte0058
		    result.RecuperateEndTime = recuperateEndTime
		else
		    System.Int32 120 = 120
		    ulong local19 = 0
		endif
        
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean TryGetServantPortraitData(Unity.Entities.Entity entity, ProjectM.Portrait.ServantPortraitData& result)

		ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		System.Int32 local6 = component.GuidHash

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.Portrait.ServantPortraitData>()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Boolean AnyInputFieldFocused()
		ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		TMPro.TMP_InputField nameServant_InputField = _Menu.NameServant_InputField

		if (nameServant_InputField.m_AllowInput != False)
		    return True
		endif
        
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField
		System.Boolean m_AllowInput = nameInputField.m_AllowInput
		return m_AllowInput
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	Unity.Entities.Entity GetTargetWorkstationEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget componentData = .GetComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>(_MenuEntity) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		TMPro.TMP_InputField nameServant_InputField = _Menu.NameServant_InputField

		if (nameServant_InputField.m_AllowInput != False)
		else
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		    TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField
		    System.Boolean m_AllowInput = nameInputField.m_AllowInput
		endif
        

		if (m_AllowInput == False)
            goto INSN_181694D7E
        endif
		keyFlags.value__ = constant7
		return

		INSN_181694D7E:
		keyFlags.value__ = constant7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>()

		list..ctor()
		this._BonusDatas = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void <OnStartRunning>b__21_0(Unity.Entities.Entity entity, ProjectM.UI.ServantCoffinstationSubMenu menu)
		ProjectM.UI.ServantCoffinstationSubMenu _Menu = this._Menu
		this._MenuEntity = entity
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Menu, local5) //(Object x, Object y)

		if (boolean == False)
		    this._Menu = menu
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu2 = this._Menu
		    ProjectM.UI.SimpleStunButton actionBox_Button = _Menu2.ActionBox_Button
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = actionBox_Button.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'HandleActionBoxButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu3 = this._Menu
		    ProjectM.UI.SimpleStunButton randomServantNameButton = _Menu3.RandomServantNameButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = randomServantNameButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'SetRandomServantName' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu4 = this._Menu
		    ProjectM.UI.SimpleStunButton largeButton = _Menu4.LargeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = largeButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		    unityAction3..ctor(this, {'HandleLargeButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu5 = this._Menu
		    ProjectM.UI.SimpleStunButton smallButton0 = _Menu5.SmallButton0
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = smallButton0.m_OnClick
		    UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		    unityAction4..ctor(this, {'HandleSmallButton0Clicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu6 = this._Menu
		    ProjectM.UI.SimpleStunButton smallButton1 = _Menu6.SmallButton1
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = smallButton1.m_OnClick
		    UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		    unityAction5..ctor(this, {'HandleSmallButton1Clicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu7 = this._Menu
		    ProjectM.UI.SimpleStunButton unitInfo_EditNameButton = _Menu7.UnitInfo_EditNameButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = unitInfo_EditNameButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		    unityAction6..ctor(this, {'HandleEditNameClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu8 = this._Menu
		    ProjectM.UI.FakeTooltip fakeTooltip = _Menu8.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    fakeTooltip.InitializeTooltip()
		    ProjectM.UI.ServantCoffinstationSubMenu _Menu9 = this._Menu
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _Menu9.FakeTooltip

		    fakeTooltip2.DisableTooltip()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void <OnStartRunning>b__21_1()
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		ProjectM.GenderType _ServantGender = this._ServantGender
		TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField

		System.String randomServantName = _ChangeNamePopup.GetRandomServantName(_ServantGender) //(GenderType genderType)

		nameInputField.text = randomServantName
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantCoffinstationSubMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ServantCoffinstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local14[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_19 = constant45
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantCoffinstationSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


