Type: MapMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnCreate()
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()
		ulong local2 = 0
		ulong local3 = 0

		texture2D..ctor(0x800, 0x800, local3, local2) //(Int32 width, Int32 height, DefaultFormat format, TextureCreationFlags flags)
		this._DefaultMap = texture2D
		UnityEngine.Texture2D _DefaultMap = this._DefaultMap

		_DefaultMap.name = "MapMenuDefaultMap"
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale>()

		dictionary..ctor()
		this._ZoneOffsets = dictionary
		ulong local7 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local9[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant46
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'DisableSendAimInput' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local15[0] = componentType2

		[instruction error - managed method being called is null]
		this._DisableSendAimInputQuery = constant53
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ResetMovementCameraDirection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local21[0] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._ResetMovementCameraDirectionQuery = constant60

		base.RequireForUpdate(_Query) //(EntityQuery query)

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CastleBuilding.TerritoryFloorSystem existingSystem3 = world3.GetExistingSystem<ProjectM.CastleBuilding.TerritoryFloorSystem>()
		this._TerritoryFloorSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.UI.UIDataSystem existingSystem5 = world5.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem5

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._LocalCharacterAccessor = constant78

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._CreateCharacterEventAccessor = constant81

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant84

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant87

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor5 = SingletonAccessor`1.Create()
		this._ServantMissionSettingsAccessor = constant90

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor6 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant93
		System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.Int32>()

		dictionary2..ctor()
		this._CryptSpawnTally = dictionary2

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor7 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant100
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		System.Boolean boolean = .HasComponent<ProjectM.Dead>(controlledEntity) //(Entity entity)

		if (boolean == False)

		    if (this._MenuMode != 2)
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass39_0 enumeratorInstance = new ProjectM.UI.MapMenuMapper/<>c__DisplayClass39_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		if (this._MenuMode != 2)
		    System.Int32 1 = 1

		    System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		    if (isInputUpInThisContext == False)

		        System.Boolean isInputUpInThisContext2 = inputState.IsInputUpInThisContext(0x400000000000) //(InputFlag flag)

		        if (isInputUpInThisContext2 == False)

		            System.Boolean isInputUpInThisContext3 = inputState.IsInputUpInThisContext(0x40000000) //(InputFlag flag)

		            if (isInputUpInThisContext3 == False)
                        goto INSN_18285075C
                    endif
		        endif
                

		        this.HandleCloseMenu()
		    endif
            

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _Target = this._Target

		    System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.ActiveServantMission>(entityManager, _Target, local2) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)
		    System.Int32 2 = 2

		    System.Boolean isInputsDownInThisContext = inputState.IsInputsDownInThisContext(2) //(InputFlag flag)

		    if (isInputsDownInThisContext == False)
                goto INSN_18285088A
            endif

		    if (this._MenuMode != 3)
                goto INSN_18285088A
            endif
		    ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		    ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu = _MapMenu.ServantMissionSubMenu

		    System.Boolean isHovered = servantMissionSubMenu.IsHovered()

		    if (isHovered != False)
                goto INSN_18285088A
            endif
		    ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		    ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu2 = _MapMenu2.ServantMissionSubMenu
		    ulong local24 = 0

		    [instruction error - managed method being called is null]
		    servantMissionSubMenu2.<CurrentMapZoneDataEntity>k__BackingField = _MapMenu2

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Terrain.MapZoneData>()

		    if (boolean2 == False)
                goto INSN_18285088A
            endif

		    System.Boolean boolean3 = ProjectM.MapUtils.TryGetZoneActiveMission()
		    ProjectM.UI.MapMenu _MapMenu3 = this._MapMenu

		    if (boolean3 != False)
                goto INSN_18285089F
            endif
		    ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu3 = _MapMenu3.ServantMissionSubMenu
		    ulong local33 = 0
		    Unity.Entities.Entity _HoveredMapZoneEntity = this._HoveredMapZoneEntity

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean3 == False)
                goto INSN_18285087A
            endif
		    ulong local36 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local36, boolean3) //(Int32 culture, Boolean bUseUserOverride)

		    INSN_18285087A:
		    Unity.Entities.Entity _HoveredMapZoneEntity2 = this._HoveredMapZoneEntity
		    servantMissionSubMenu3.<CurrentMapZoneDataEntity>k__BackingField = _HoveredMapZoneEntity2

		    INSN_18285088A:
		    return

		    INSN_18285089F:
		      = local36.

		    local36.Hide()
		    ProjectM.UI.MapMenu_AbortMissionPopup _AbortMissionPopup = this._AbortMissionPopup
		    System.Action action = new System.Action()

		    action..ctor(servantMissionSubMenu3, {'<HandleInput>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    _AbortMissionPopup.Show(action) //(Action confirmAction)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void HandleCloseMenu()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		System.Boolean boolean = .HasComponent<ProjectM.Dead>(controlledEntity) //(Entity entity)

		Unity.Entities.World world = base.World

		if (boolean == False)

		    ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)
		else
		    System.Int32 7 = 7

		    ProjectM.UI.HUDMenuManager.GoToMenu(world, 7) //(World clientWorld, HUDMenuType menu)
		endif
        
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu = _MapMenu.ServantMissionSubMenu

		servantMissionSubMenu.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Boolean IsDead()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		System.Boolean boolean = .HasComponent<ProjectM.Dead>(controlledEntity) //(Entity entity)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	ProjectM.UI.MapMenu GetMapMenu()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize(this, local3) //(MapMenuMapper componentSystem, <>c__DisplayClass42_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetMapMenu_LambdaJob0_entityQuery = this.<>GetMapMenu_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetMapMenu_LambdaJob0_profilerMarker = this.<>GetMapMenu_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0>(local7, <>GetMapMenu_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return local3
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnStartRunning_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant13 == 0)

		    Unity.Entities.World world = .World

		    .AddInputContext()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean = .AddComponent<ProjectM.DisableSendAimInput>(entity) //(Entity entity)

		    ProjectM.UI.MapMenu mapMenu = .GetMapMenu()

		    if (mapMenu == 2)
		        UnityEngine.RectTransform inBindingNode = mapMenu.InBindingNode

		        [instruction error - managed method being called is null]
		    endif
            

		    if (mapMenu != 3)
                goto INSN_1828529F2
            endif
		    ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu = mapMenu.ServantMissionSubMenu
		    ProjectM.UI.SimpleStunButton exitButton = servantMissionSubMenu.ExitButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = exitButton.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu2 = mapMenu.ServantMissionSubMenu
		    ProjectM.UI.SimpleStunButton exitButton2 = servantMissionSubMenu2.ExitButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = exitButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor()

		    m_OnClick2.AddListener(unityAction) //(UnityAction call)
		      = unityAction.
		      = unityAction.
		    ProjectM.UI.MapMenu_AbortMissionPopup abortMissionPopupPrefab = mapMenu.AbortMissionPopupPrefab

		    ProjectM.UI.MapMenu_AbortMissionPopup mapMenu_AbortMissionPopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.MapMenu_AbortMissionPopup>()
		    ulong local40 = 0

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.MapMenu_AbortMissionPopup>(abortMissionPopupPrefab, local40) //(T behaviour, Boolean isActive)

		    INSN_1828529F2:

		    if (mapMenu_AbortMissionPopup == 0)
                goto INSN_182852A0E
            endif

		    abortMissionPopupPrefab.Clear()

		    INSN_182852A0E:
		    . = 0
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local2 = 0

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		if (this._MenuMode != 3)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _InteractBuff = this._InteractBuff

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, _InteractBuff, local2) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopInteractingWithObjectEvent>(entityManager2, local2) //(EntityManager entityManager, T eventData)
		    endif
            
		    ProjectM.UI.MapMenu_AbortMissionPopup _AbortMissionPopup = this._AbortMissionPopup
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_AbortMissionPopup, local13) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182852BBE
            endif
		    ProjectM.UI.MapMenu_AbortMissionPopup _AbortMissionPopup2 = this._AbortMissionPopup

		    UnityEngine.GameObject gameObject = _AbortMissionPopup2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)

		    INSN_182852BBE:

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.EntityQuery _DisableSendAimInputQuery = this._DisableSendAimInputQuery

		    .DestroyEntity(_DisableSendAimInputQuery) //(EntityQuery entityQuery)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    Unity.Entities.EntityQuery _ResetMovementCameraDirectionQuery = this._ResetMovementCameraDirectionQuery

		    .DestroyEntity(_ResetMovementCameraDirectionQuery) //(EntityQuery entityQuery)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnUpdate()
		System.Int64 local1 = 0x19C0
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 336
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 376
		ulong local10 = 0
		ulong local11 = 0
		System.Int64 local12 = 0x848
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 local13 = new ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0()
		ulong local14 = 0

		local13..ctor()
		local13.<>4__this = this
		this._UnlockedWaypoints = local3
		ProjectM.UI.MapMenu local15 = this._MapMenu
		ulong local16 = 0
		ulong local17 = 0

		System.Boolean local18 = UnityEngine.Object.op_Equality(local15, local17) //(Object x, Object y)

		if (local18 != False)
		    ulong local19 = 0

		    ProjectM.UI.MapMenu local20 = this.GetMapMenu()
		    this._MapMenu = local20
		    ProjectM.UI.MapMenu local21 = this._MapMenu
		    ulong local22 = 0
		    ulong local23 = 0

		    System.Boolean local24 = UnityEngine.Object.op_Equality(local21, local23) //(Object x, Object y)

		    if (local24 != False)
                goto INSN_18285707E
            endif
		    ProjectM.UI.MapMenu local25 = this._MapMenu
		    ulong local26 = 0

		    local25.Initialize()
		    ProjectM.UI.MapMenu local27 = this._MapMenu
		    UnityEngine.UI.Button local28 = local27.TravelToNetherButton
		    UnityEngine.UI.Button/ButtonClickedEvent local29 = local28.m_OnClick
		    ulong local30 = 0

		    local29.RemoveAllListeners()
		    ProjectM.UI.MapMenu local31 = this._MapMenu
		    UnityEngine.UI.Button local32 = local31.TravelToNetherButton
		    UnityEngine.UI.Button/ButtonClickedEvent local33 = local32.m_OnClick
		    UnityEngine.Events.UnityAction local34 = new UnityEngine.Events.UnityAction()
		    ulong local35 = 0

		    local34..ctor(this, {'TravelToNetherWorld_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local36 = 0

		    local33.AddListener(local34) //(UnityAction call)
		    ProjectM.UI.MapMenu local37 = this._MapMenu
		    ProjectM.UI.SimpleStunButton local38 = local37.SpawnButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent local39 = local38.m_OnClick
		    ulong local40 = 0

		    local39.RemoveAllListeners()
		    ProjectM.UI.MapMenu local41 = this._MapMenu
		    ProjectM.UI.SimpleStunButton local42 = local41.SpawnButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent local43 = local42.m_OnClick
		    UnityEngine.Events.UnityAction local44 = new UnityEngine.Events.UnityAction()
		    ulong local45 = 0

		    local44..ctor(this, {'SpawnButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local46 = 0

		    local43.AddListener(local44) //(UnityAction call)
		    ProjectM.UI.MapMenu local47 = this._MapMenu

		    UnityEngine.Canvas local48 = local47.GetComponentInParent<UnityEngine.Canvas>()
		    this._Canvas = local48
		    Unity.Entities.Entity local49 = this._ServantMissionSubMenuEntity
		    ulong local50 = 0

		    [instruction error - managed method being called is null]
		    ulong local51 = 0

		    [instruction error - managed method being called is null]

		    if (local48 != 0)
		        ulong local52 = 0

		        Unity.Entities.EntityManager local53 = base.EntityManager
		        ulong local54 = 0
		        Unity.Entities.Entity local55 = this._ServantMissionSubMenuEntity

		        .DestroyEntity(local55) //(Entity entity)
		    endif
            
		    ProjectM.UI.MapMenu local56 = this._MapMenu
		    ProjectM.UI.ServantMissionSubMenu local57 = local56.ServantMissionSubMenu
		    ulong local58 = 0

		    Unity.Entities.EntityManager local59 = base.EntityManager
		    ulong local60 = 0

		    Unity.Entities.Entity local61 = local57.CreateEntity(local59) //(EntityManager entityManager)
		    this._ServantMissionSubMenuEntity = local61
		    ProjectM.UI.MapMenu local62 = this._MapMenu
		    ProjectM.UI.MapPanAndZoom local63 = local62.ParentPanAndZoom
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> local64 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		    local64..ctor(local13, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    local63.OnDrag = local64
		    ProjectM.UI.MapMenu local65 = this._MapMenu
		    ProjectM.UI.MapPanAndZoom local66 = local65.ParentPanAndZoom
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> local67 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		    local67..ctor(local13, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    local66.OnScroll = local67
		    ProjectM.UI.MapMenu local68 = this._MapMenu
		    ProjectM.UI.MapPanAndZoom local69 = local68.PanAndZoom
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> local70 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		    local70..ctor(local13, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    local69.OnClick = local70
		endif
        
		ProjectM.UI.MapMenu local71 = this._MapMenu
		ProjectM.UI.ServantMissionSubMenu local72 = local71.ServantMissionSubMenu
		ulong local73 = 0

		UnityEngine.GameObject local74 = local72.gameObject
		System.Boolean local75 = this._MenuMode == 3
		ulong local76 = 0

		StunShared.UI.UIHelper.SetActive(local74, local75) //(GameObject gameObject, Boolean isActive)

		if (this._MenuMode != 2)
            goto INSN_1828537FC
        endif

		System.Boolean local77 = .HasSingleton()

		if (local77 == False)
            goto INSN_1828537FC
        endif

		Unity.Entities.Entity local78 = .GetSingletonEntity()
		ulong local79 = 0

		Unity.Entities.EntityManager local80 = base.EntityManager

		System.Boolean local81 = .HasComponent<ProjectM.Dead>(local78) //(Entity entity)

		if (local81 != False)
            goto INSN_1828537FC
        endif
		ulong local82 = 0

		Unity.Entities.World local83 = base.World
		ulong local84 = 0
		ulong local85 = 0

		ProjectM.UI.HUDMenuManager.GoToMenu(local83, local85) //(World clientWorld, HUDMenuType menu)

		INSN_1828537FC:
		ProjectM.UI.MapMenu local86 = this._MapMenu
		ulong local87 = 0
		ProjectM.UI.HUDElementType local88 = local86.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(local88) //(HUDElementType elementType)
		ProjectM.UI.UIDataSystem local89 = this._UIDataSystem
		local13.localPlayerEntity = local86
		local13.localUserEntity = local86
		ulong local90 = 0

		System.Boolean local91 = .HasLocalControlled

		if (local91 == False)
            goto INSN_182853864
        endif
		ulong local92 = 0

		System.Boolean local93 = .HasLocalUser

		if (local93 == False)
            goto INSN_182853864
        endif
		ulong local94 = 0

		System.Boolean local95 = .HasCamera

		INSN_182853864:
		ulong local96 = 0
		local13.localPlayerExists = local96
		ProjectM.Terrain.TerrainManager local98 = this._TerrainManager

		System.Boolean local99 = this.TryGetZoneMapData()
		ProjectM.UI.MapMenu local100 = this._MapMenu

		if (local13.playerZoneType == 2)
            goto INSN_1828570CD
        endif
		ulong local101 = 0
		System.Int64 local102 = 1
		UnityEngine.RectTransform local103 = local100.MapNode

		[instruction error - managed method being called is null]
		ProjectM.UI.MapMenu local104 = this._MapMenu
		ulong local105 = 0
		ulong local106 = 0
		UnityEngine.RectTransform local107 = local104.NoMapNode

		[instruction error - managed method being called is null]

		if (local99 == False)
            goto INSN_182853961
        endif
		this._LastHasMapData = local99
		Unity.Mathematics.float4x4 local108 = local13.projectionMatrix
		this._LastMapProjection = local108
		Unity.Mathematics.float4 local109 = local13.projectionMatrix.c1
		this._LastMapProjection.c1 = local109
		Unity.Mathematics.float4 local110 = local13.projectionMatrix.c2
		this._LastMapProjection.c2 = local110
		Unity.Mathematics.float4 local111 = local13.projectionMatrix.c3
		this._LastMapProjection.c3 = local111
		this._LastZoneMapTexture = local3
		ProjectM.Terrain.WorldZone local112 = local13.playerZoneType
		this._LastPlayerZone = local112

		INSN_182853961:
		System.Boolean local113 = this._LastHasMapData
		Unity.Mathematics.float4x4 local114 = this._LastMapProjection
		local13.projectionMatrix = local114
		Unity.Mathematics.float4 local115 = this._LastMapProjection.c1
		local13.projectionMatrix.c1 = local115
		Unity.Mathematics.float4 local116 = this._LastMapProjection.c2
		local13.projectionMatrix.c2 = local116
		Unity.Mathematics.float4 local117 = this._LastMapProjection.c3
		local13.projectionMatrix.c3 = local117
		UnityEngine.Texture2D local118 = this._LastZoneMapTexture
		ProjectM.Terrain.WorldZone local119 = this._LastPlayerZone
		local13.playerZoneType = local119
		ProjectM.UI.MapMenu local120 = this._MapMenu
		LocalizedText local121 = local120.MapInfoText
		StunLocalization.LocalizationKey local122 = local120.NoMapFoundKey
		ulong local123 = 0

		local121.Set(local122) //(LocalizationKey localizationKey)

		if ( != local3)
            goto INSN_182853AF3
        endif
		UnityEngine.Texture2D local124 = this._DefaultMap
		ulong local127 = 0

		UnityEngine.Matrix4x4 local128 = ProjectM.Terrain.WorldZoneCollectionAuthoring.CalculateMapProjectionMatrix()
		System.Single local129 = local128.m01
		System.Single local130 = local128.m02
		System.Single local131 = local128.m03
		ulong local133 = 0

		Unity.Mathematics.float4x4 local134 = Unity.Mathematics.float4x4.op_Implicit()
		local13.projectionMatrix = constant189
		Unity.Mathematics.float4 local135 = local134.c1
		local13.projectionMatrix.c1 = local135
		Unity.Mathematics.float4 local136 = local134.c2
		local13.projectionMatrix.c2 = local136
		Unity.Mathematics.float4 local137 = local134.c3
		local13.projectionMatrix.c3 = local137
		local13.playerZoneType = 1

		INSN_182853AF3:
		ProjectM.Network.NetworkId local138 = ProjectM.Network.NetworkId.Empty
		local13.recommendedCryptSpawn = local138
		System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.Int32> local139 = this._CryptSpawnTally

		local139.Clear()

		if (this._MenuMode != 2)
            goto INSN_1828541AD
        endif
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_1 local140 = new ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_1()
		ulong local141 = 0

		local140..ctor()
		local140.CS$<>8__locals1 = local13
		ulong local142 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		local140.cryptSelectionList = local142
		ulong local143 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local144 = base.Entities
		ulong local145 = 0
		ulong local146 = 0

		.ScheduleTimeInitialize(this, local140) //(MapMenuMapper componentSystem, <>c__DisplayClass46_1 displayClass)
		ulong local147 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local148 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local149 = 0

		System.Boolean local150 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local150 == False)
            goto INSN_182853C5F
        endif
		 += 8

		INSN_182853C5F:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local151 = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local152 = 0
		Unity.Profiling.ProfilerMarker local153 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local145, local148, local151) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local155 = 1
		ulong local156 = 0
		ulong local158 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local145) //(IntPtr markerPtr)

		if (constant213 != 0)
            goto INSN_182857209
        endif

		if (local155 == 0)
            goto INSN_182853D26
        endif
		System.UInt32 local159 = local155 - 1

		INSN_182853D26:
		ulong local160 = 0

		.WriteToDisplayClass(local140) //(<>c__DisplayClass46_1 displayClass)
		ulong local161 = 0

		[instruction error - managed method being called is null]
		ulong local162 = 0
		ulong local163 = 0

		.ScheduleTimeInitialize()
		ulong local164 = 0

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local165 = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local166 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(local162, local148, local165) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local159 += 1
		ulong local168 = 0
		ulong local169 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local162) //(IntPtr markerPtr)

		if (local165 != 0)
            goto INSN_182857214
        endif

		if (local159 == 0)
            goto INSN_182853E84
        endif
		System.UInt32 local170 = local159 - 1
		local159 = local170
		if ( == 0x5A1) local159 = local170

		INSN_182853E84:
		ulong local171 = 0

		[instruction error - managed method being called is null]

		System.Int32 local173 = .Length

		if (local168 >= local173)
            goto INSN_182853FC8
        endif

		ProjectM.CryptSelection local174 = .Item
		ulong local175 = 0
		ProjectM.Network.NetworkId local176 = ProjectM.Network.NetworkId.Empty

		[instruction error - managed method being called is null]

		if (local174 != 0)
            goto INSN_182853FB5
        endif
		throw new System.NullReferenceException()

		if (local177 != 0)
            goto INSN_182853F7D
        endif
		System.Int64 local178 = 1
		throw new System.NullReferenceException()
		local168 += 1

		INSN_182853F7D:

		System.Int32 local180 = local168.Item
		System.Int32 local181 = local180 + 1
		throw new System.NullReferenceException()

		INSN_182853FB5:
		local168 += 1

		INSN_182853FC8:

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> local183 = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> local185 = local183.current

		System.Boolean local186 = .MoveNext()

		if (local186 == False)
            goto INSN_1828540F6
        endif
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 local187 = local140.CS$<>8__locals1
		ProjectM.Network.NetworkId local188 = local187.recommendedCryptSpawn
		ulong local189 = 0
		ProjectM.Network.NetworkId local190 = ProjectM.Network.NetworkId.Empty

		[instruction error - managed method being called is null]

		if (local186 != False)
            goto INSN_1828540D2
        endif

		if (local168 <= local168)
            goto INSN_182854010
        endif
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 local191 = local140.CS$<>8__locals1
		local191.recommendedCryptSpawn = 0

		INSN_1828540D2:
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 local192 = local140.CS$<>8__locals1
		local192.recommendedCryptSpawn = 0

		INSN_1828540F6:
		local159 += 1
		ulong local194 = 0

		.Dispose()

		if (local172 != 0)
            goto INSN_182857247
        endif

		if (local159 == 0)
            goto INSN_18285418C
        endif
		System.UInt32 local195 = local159 - 1
		local159 = local195
		if ( == 0x741) local159 = local195

		INSN_18285418C:

		.Dispose()

		INSN_1828541AD:
		ulong local196 = 0

		Unity.Entities.World local197 = .World

		ProjectM.UI.RevealMapPresentationSystem local198 = local197.GetExistingSystem<ProjectM.UI.RevealMapPresentationSystem>()

		if (local197 <= 1)
            goto INSN_1828541E6
        endif

		if (local198 != 5)
            goto INSN_18285420A
        endif

		INSN_1828541E6:
		ulong local199 = 0
		ProjectM.Terrain.WorldZone local200 = local13.playerZoneType

		local198.SetZoneOverride(local200) //(WorldZone zoneOverride)

		INSN_18285420A:

		System.Int32 local201 = local124.width

		System.Int32 local202 = local124.height
		ulong local203 = 0

		UnityEngine.Rect local204 = .rect
		ulong local206 = 0

		[instruction error - managed method being called is null]
		  = local206.
		ulong local207 = 0

		UnityEngine.Rect local208 = .rect
		ulong local210 = 0

		[instruction error - managed method being called is null]
		ulong local211 = 0

		[instruction error - managed method being called is null]

		if (local208 != 0)
            goto INSN_18285430C
        endif

		if (constant298 <= constant293)
            goto INSN_182854310
        endif

		INSN_18285430C:

		INSN_182854310:
		ProjectM.Terrain.WorldZone local213 = local13.playerZoneType
		System.Int32 local214 = local213.value__

		.set_Item()
		System.Single local215 = local208.m_Width
		local129 = local215
		ulong local216 = 0

		[instruction error - managed method being called is null]

		if (local215 != 0)
            goto INSN_1828543D2
        endif

		INSN_1828543D2:
		System.Single local217 = this._ZoomAdjustData.ZoomAdjust
		ulong local218 = 0

		[instruction error - managed method being called is null]

		if (this != 0)
            goto INSN_18285440B
        endif

		INSN_18285440B:
		UnityEngine.Vector2 local219 = this._ZoomAdjustData.RelRectPosition
		ulong local220 = 0

		[instruction error - managed method being called is null]

		if (this != 0)
            goto INSN_182854436
        endif

		INSN_182854436:
		System.Int32 local222 = local213.value__

		.set_Item()

		..ctor()
		ulong local223 = 0

		UnityEngine.Vector2 local224 = UnityEngine.Vector2.zero
		System.Single local225 = this._ZoomAdjustData.RelRectPosition.y
		UnityEngine.Vector2 local226 =  * this._ZoomAdjustData.RelRectPosition
		System.Single local227 = this._PanAdjust.y
		this._PanAdjust.y = local227
		. = 0
		ulong local228 = 0

		UnityEngine.Texture2D local229 = local198.GetRevealTexture()
		local13.revealMaskTexture = local229
		  = local229.
		local13.mapTexture = local229
		UnityEngine.UI.RawImage local230 = local13.mapTexture
		ulong local231 = 0

		UnityEngine.RectTransform local232 = local230.rectTransform
		ulong local235 = 0

		local232.set_sizeDelta()
		UnityEngine.UI.RawImage local236 = local13.mapTexture
		ulong local237 = 0

		local236.texture = local124
		UnityEngine.UI.RawImage local238 = local13.mapTexture

		UnityEngine.Material local239 = local238.materialForRendering
		ulong local240 = 0
		UnityEngine.Texture2D local241 = local13.revealMaskTexture

		local239.SetTexture("_RevealAlphaTexture", local241) //(String name, Texture value)
		UnityEngine.UI.RawImage local242 = local13.mapTexture

		UnityEngine.Material local243 = local242.materialForRendering
		ulong local244 = 0

		local243.SetTexture("_MapTexture", local124) //(String name, Texture value)
		UnityEngine.UI.RawImage local245 = local13.mapTexture

		UnityEngine.Material local246 = local245.materialForRendering
		ulong local247 = 0
		ulong local248 = 0

		local246.SetVector("_VisionData", local247) //(String name, Vector4 value)
		  = local246.
		  = local246.
		ulong local249 = 0

		UnityEngine.RectTransform local250 = local246.rectTransform
		ProjectM.Terrain.WorldZone local252 = local13.playerZoneType

		.AdjustPan()
		Unity.Mathematics.float4x4 local253 = local13.projectionMatrix
		Unity.Mathematics.float4 local254 = local13.projectionMatrix.c1
		Unity.Mathematics.float4 local255 = local13.projectionMatrix.c2
		Unity.Mathematics.float4 local256 = local13.projectionMatrix.c3
		ulong local257 = 0

		UnityEngine.Matrix4x4 local258 = Unity.Mathematics.float4x4.op_Implicit()
		System.Single local259 = local258.m01
		System.Single local260 = local258.m02
		System.Single local261 = local258.m03
		System.Single local262 =  * 0.5
		System.Single local263 =  * 0.5
		ulong local265 = 0

		UnityEngine.Matrix4x4 local266 = UnityEngine.Matrix4x4.Scale()
		System.Single local267 = local266.m01
		System.Single local268 = local266.m02
		System.Single local269 = local266.m03
		ulong local270 = 0
		ulong local271 = 0
		ulong local272 = 0

		UnityEngine.Quaternion local273 = UnityEngine.Quaternion.Euler(local263, local272, local271) //(Single x, Single y, Single z)

		UnityEngine.Matrix4x4 local276 = UnityEngine.Matrix4x4.TRS()
		System.Single local278 = local276.m01
		System.Single local279 = local276.m02
		System.Single local280 = local276.m03
		ulong local282 = 0

		UnityEngine.Matrix4x4 local283 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single local286 = local283.m01
		System.Single local287 = local283.m02
		System.Single local288 = local283.m03
		ulong local289 = 0

		UnityEngine.Matrix4x4 local290 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single local291 = local290.m01
		System.Single local292 = local290.m02
		System.Single local293 = local290.m03
		local13.worldToAnchoredSpace = constant376
		local13.worldToAnchoredSpace.m01 = local291
		local13.worldToAnchoredSpace.m02 = constant376
		local13.worldToAnchoredSpace.m03 = local291
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 local294 = new ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2()
		ulong local295 = 0

		local294..ctor()
		local294.CS$<>8__locals2 = local13
		local294.terrainManager = local13
		ulong local296 = 0
		local294.playerTranslation = local296
		local294. = local296
		local294.localPlayerTeam = local296
		local294. = local296
		local294. = local296
		local294. = local296

		if ( == 0)
            goto INSN_182854DF5
        endif
		ulong local297 = 0

		Unity.Entities.EntityManager local298 = .EntityManager

		Unity.Transforms.Translation local299 = .GetComponentData<Unity.Transforms.Translation>()
		  = local299.
		local294. = local299
		ulong local300 = 0

		Unity.Entities.EntityManager local301 = .EntityManager

		Unity.Transforms.Rotation local302 = .GetComponentData<Unity.Transforms.Rotation>()
		ulong local303 = 0

		Unity.Entities.EntityManager local304 = .EntityManager

		ProjectM.Team local305 = .GetComponentData<ProjectM.Team>()
		local294.localPlayerTeam = constant395
		  = local305.
		local294. = local305
		ulong local306 = 0

		Unity.Entities.EntityManager local307 = .EntityManager

		ProjectM.Vision local308 = .GetComponentData<ProjectM.Vision>()
		ulong local309 = 0

		TValue local310 = .Value
		local294.visionRange = constant400
		  = local294.
		local291 = local292
		  = local213.
		  = local213.
		  = local213.
		  = local213.
		ulong local312 = 0

		Unity.Mathematics.float4 local313 = Unity.Mathematics.math.mul()
		  = local213.
		  = local213.
		  = local213.
		  = local213.
		ulong local317 = 0

		Unity.Mathematics.float4 local318 = Unity.Mathematics.math.mul()
		System.Single local319 =  * 0.75
		System.Single local320 =  * 1.25
		local294.visionRange = local320

		[instruction error - managed method being called is null]
		  = local318.
		ulong local322 = 0

		local318.SetVector("_VisionData", local296) //(String name, Vector4 value)

		INSN_182854DF5:
		System.Int64 local323 = 4
		System.UInt32 local324 = local323 - 1

		..ctor()
		ulong local325 = 0

		ProjectM.TeamChecker local326 = ProjectM.TeamChecker.Create()
		System.Int64 local327 = 2
		local294.teamChecker = constant423
		System.Int32 local328 = local326._GetUnitTeam.m_TypeIndex
		local294.teamChecker = local328



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnMapIconHoverChange(System.Boolean hover)
		this._MapIconHover = hover
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void RenderTooltip(Unity.Entities.EntityManager entityManager, ProjectM.UI.MapMenu mapMenu, Unity.Entities.Entity targetEntity, ProjectM.PrefabCollectionSystem prefabCollectionSystem, SingletonAccessor`1<ProjectM.ServerTime> serverTimeAccessor, SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton> servantMissionSettingsAccessor, ProjectM.UI.MapMenu_AbortMissionPopup abortMissionPopup, ProjectM.TeamChecker teamChecker, ProjectM.ManagedDataRegistry managedDataRegistry, ProjectM.UI.MapTooltipType tooltipType, ProjectM.UI.MapZoneTooltipData mapZoneTooltipData, ProjectM.UI.PylonTooltipData pylonTooltipData)
		ulong local13 = 0
		ulong local14 = 0

		if (this._MapIconHover != local13)

		    if (this._MapIconHover != local13)

		        if (this._MapIconHover != local13)

		            if (local14 != 1)
		                MapTooltip tooltip = mapMenu.Tooltip

		                UnityEngine.GameObject gameObject = tooltip.gameObject
		                ulong local19 = 0

		                StunShared.UI.UIHelper.SetActive(gameObject, local19) //(GameObject gameObject, Boolean isActive)
		                ulong local20 = 0
		                tooltip._CurrentId = local20
		                tooltip. = local20
		                tooltip._CurrentId.PylonTeam = local20
		                tooltip. = local20
		                tooltip. = local20
		                tooltip. = local20
		            else

		                ..ctor()
		                targetEntity. = local13
		                  = targetEntity.
		                  = targetEntity.

		                .GetAlliedUsers()
		                MapTooltip tooltip2 = mapMenu.Tooltip

		                tooltip2.Show()
		            endif
                    
		            return
		        endif
                
		        MapTooltip tooltip3 = mapMenu.Tooltip
		    endif
            

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)
                goto INSN_182857832
            endif

		    UnityEngine.GameObject gameObject2 = .gameObject

		    System.Boolean activeInHierarchy = gameObject2.activeInHierarchy

		    if (activeInHierarchy == False)

		        INSN_182857832:
		        ProjectM.UI.ServantMissionSubMenu servantMissionSubMenu = mapMenu.ServantMissionSubMenu
		        UnityEngine.GameObject parent_SelectServant = servantMissionSubMenu.Parent_SelectServant
		        ulong local36 = 0

		        System.Boolean activeInHierarchy2 = parent_SelectServant.activeInHierarchy

		        if (activeInHierarchy2 == False)

		            T singleton = parent_SelectServant.GetSingleton()
		              = .
		              = .
		              = .

		            T singleton2 = parent_SelectServant.GetSingleton()
		              = .

		            Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> buffer = .GetBuffer<ProjectM.ActiveServantMission>(local36) //(Entity entity)
		            MapTooltip tooltip4 = mapMenu.Tooltip
		              = local36.
		              = local36.
		              = local36.
		            local36 += 8
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		            tooltip4.ShowMission()
		        endif
                
		          = targetEntity.
		          = targetEntity.
		          = targetEntity.

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZoneDiscoverableElement> buffer2 = .GetBuffer<ProjectM.Terrain.MapZoneDiscoverableElement>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZoneDiscoverableElement> dynamicBuffer = .Reinterpret<ProjectM.Terrain.MapZoneDiscoverableElement>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = targetEntity.
		        MapTooltip tooltip5 = mapMenu.Tooltip
		          = targetEntity.
		          = targetEntity.
		          = entityManager.

		        tooltip5.Show()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Single CalcMapRegionNameAlpha(System.Single zoomScale, System.Single minScale, System.Single maxScale, System.Single alphaStartThreshold, System.Single alphaEndThreshold)
		  = maxScale * .
		  = maxScale * .
		ulong local7 = 0
		maxScale = minScale
		ulong local8 = 0

		System.Double double = StunShared.UI.Motion2DEasings.easeInOutCubic(local7, local8, minScale, maxScale) //(Double t, Double b, Double c, Double d)
		return double



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Boolean MapIconTargetIsInUserRespawnPointOwnerBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.MapIconTargetEntity mapIconTargetEntityComp, System.Int32& spawnPointBufferIndexOut)

		System.Boolean boolean = .HasComponent<ProjectM.RespawnPointOwnerBuffer>(userEntity) //(Entity entity)

		if (boolean == False)
		    return boolean
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> buffer = .GetBuffer<ProjectM.RespawnPointOwnerBuffer>()
		ulong local7 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182850F61
        endif
		System.Byte generation = mapIconTargetEntityComp.TargetNetworkId.Generation

		T item = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_182850F7B
        endif
		local7 += 1

		System.Int32 length2 = .Length

		INSN_182850F61:
		ulong local15 = 0
		return local15

		INSN_182850F7B:
		spawnPointBufferIndexOut.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Boolean MapIconTargetIsInUserRespawnPointOwnerBuffer(Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> spawnPointBuffer, ProjectM.MapIconTargetEntity mapIconTargetEntityComp, System.Int32& spawnPointBufferIndexOut)
		ulong local3 = 0

		System.Int32 length = spawnPointBuffer.Length

		if (length > 0)
		    System.Byte generation = mapIconTargetEntityComp.TargetNetworkId.Generation

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_1828510A5
            endif
		    local3 += 1

		    System.Int32 length2 = spawnPointBuffer.Length
		endif
        
		ulong local11 = 0
		return local11

		INSN_1828510A5:
		spawnPointBufferIndexOut.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SendSpawnEvent(System.Boolean respawn, ProjectM.SpawnLocationSelector spawnLocationSelector, ProjectM.Network.NetworkId spawnLocationIcon, System.Int32 spawnLocationIndex)
		ProjectM.Network.SpawnLocationType local5 = spawnLocationSelector.LocationType

		if (respawn == False)

		    System.Boolean boolean = .HasSingleton()

		    if (boolean == False)

		        Unity.Entities.World world = base.World
		        System.Int32 13 = 13

		        ProjectM.UI.HUDMenuManager.GoToMenu(world, 13) //(World clientWorld, HUDMenuType menu)
		    else

		        T singleton = .GetSingleton()
		        ulong local11 = 0
		          = .
		          = .
		          = .

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CreateCharacterEvent>(entityManager, local11) //(EntityManager entityManager, T eventData)
		    else

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.CharacterRespawnEvent>()
		    endif
            

		    if (local5 == 0)
                goto INSN_182857CF3
            endif

		    if (local5 == 0)
                goto INSN_182857D3A
            endif

		    if (local5 == 0)
                goto INSN_182857D26
            endif

		    if (local5 != 1)
                goto INSN_182857D11
            endif

		    INSN_182857CF3:
		    ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		    ProjectM.UISoundType spawnCryptClickSound = _MapMenu.SpawnCryptClickSound
		    ProjectM.UISoundMapping mapSoundMapping = _MapMenu.MapSoundMapping

		    ProjectM.Audio.UIAudio.Play(mapSoundMapping, spawnCryptClickSound) //(UISoundMapping soundMapping, UISoundType soundType)

		    INSN_182857D11:
		    return

		    INSN_182857D26:
		    ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu

		    INSN_182857D3A:
		    ProjectM.UI.MapMenu _MapMenu3 = this._MapMenu
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SpawnButton_OnClick()

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        ulong local6 = 0
		        System.Int32 1 = 1

		        System.Int32 int32 = UnityEngine.Random.Range(local6, 1) //(Int32 minInclusive, Int32 maxExclusive)

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit(local6) //(String b)
		          = fixedString64.

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CreateCharacterEvent>()
		        return
		    endif
            

		    T singleton = .GetSingleton()
		    ulong local15 = 0
		      = .
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.CreateCharacterEvent>(entityManager2, local15) //(EntityManager entityManager, T eventData)
		endif
        
		ulong local19 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.CharacterRespawnEvent>(entityManager3, local19) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void UpdateContextEntries()
		System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache = this._MapMenuContextEntriesCache

		_MapMenuContextEntriesCache.Clear()
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache2 = this._MapMenuContextEntriesCache
		ulong local4 = 0
		ulong local5 = 0
		StunLocalization.LocalizationKey panMapKey = _MapMenu.PanMapKey

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x100000, panMapKey, _MapMenuContextEntriesCache2, local4, local5) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache3 = this._MapMenuContextEntriesCache
		StunLocalization.LocalizationKey zoomKey = _MapMenu2.ZoomKey

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x200000, zoomKey, _MapMenuContextEntriesCache3, local4, local5) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		ProjectM.UI.MapMenuMode _MenuMode = this._MenuMode

		if (_MenuMode == 0)
		    ProjectM.UI.MapMenu _MapMenu3 = this._MapMenu
		    System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache4 = this._MapMenuContextEntriesCache
		    StunLocalization.LocalizationKey addRemoveMarkerKey = _MapMenu3.AddRemoveMarkerKey

		    ProjectM.UI.InputContextsCollection.AddActionToCache(0x400000, addRemoveMarkerKey, _MapMenuContextEntriesCache4, local4, local5) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		endif
        

		if (_MenuMode == 2)
            goto INSN_182859B53
        endif
		ProjectM.UI.MapMenu _MapMenu4 = this._MapMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache5 = this._MapMenuContextEntriesCache
		StunLocalization.LocalizationKey closeKey = _MapMenu4.CloseKey

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x40000000, closeKey, _MapMenuContextEntriesCache5, local4, local5) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)

		INSN_182859B53:
		ProjectM.UI.MapMenu _MapMenu5 = this._MapMenu
		ProjectM.UI.InputContextsCollection controllerInputContexts = _MapMenu5.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		System.Collections.Generic.List`1<InputContextEntry/Data> _MapMenuContextEntriesCache6 = this._MapMenuContextEntriesCache

		entryGroup.RefreshEntries(_MapMenuContextEntriesCache6) //(List`1 entryData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Boolean IsPositionInRevealedArea(UnityEngine.RectTransform rectTransform, UnityEngine.Texture2D revealMaskTexture, UnityEngine.Matrix4x4 worldToAnchoredSpace, UnityEngine.Vector2 worldPosition)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(revealMaskTexture, local5) //(Object x, Object y)

		if (boolean == False)

		    [instruction error - managed method being called is null]
		    System.Single single = worldToAnchoredSpace.m01
		    System.Single single2 = worldToAnchoredSpace.m02
		    System.Single single3 = worldToAnchoredSpace.m03

		    UnityEngine.Vector3 vector3 = .MultiplyPoint()

		    System.Boolean isPositionInRevealedArea = ProjectM.UI.MapMenuMapper.IsPositionInRevealedArea()
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Boolean IsPositionInRevealedArea(UnityEngine.RectTransform rectTransform, UnityEngine.Texture2D revealMaskTexture, UnityEngine.Vector2 anchoredPosition)
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(revealMaskTexture, local5) //(Object x, Object y)

		if (boolean == False)

		    System.Int32 width = revealMaskTexture.width

		    System.Int32 height = revealMaskTexture.height

		    UnityEngine.Rect rect = .rect

		    [instruction error - managed method being called is null]
		    System.Single local13 =  * 0.5

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Single local16 =  * 0.5

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    UnityEngine.Color pixel = .GetPixel()
		    ulong local21 = 0
		    return pixel
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Boolean CheckShowPolygon(UnityEngine.RectTransform rectTransform, UnityEngine.Texture2D revealMaskTexture, UnityEngine.Matrix4x4 worldToAnchoredSpace, UnityEngine.Vector2 mapMousePosition, Unity.Collections.NativeArray`1<Unity.Mathematics.float2>& polygon)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(revealMaskTexture, local6) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    if (boolean > False)
		        System.Single single = worldToAnchoredSpace.m01
		        System.Single single2 = worldToAnchoredSpace.m02
		        System.Single single3 = worldToAnchoredSpace.m03

		        UnityEngine.Vector3 vector3 = .MultiplyPoint()
		        single3 = single2

		        System.Boolean isPositionInRevealedArea = ProjectM.UI.MapMenuMapper.IsPositionInRevealedArea()

		        if (isPositionInRevealedArea != False)
                    goto INSN_18284FD99
                endif
		        local8 += 1
		        local8 += 8
		    endif
            
		else
		    System.Int64 local20 = 1
		endif
        
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void UpdateHelpText(System.Boolean localPlayerExists)
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		UnityEngine.GameObject parent_RelicSense = _MapMenu.Parent_RelicSense
		System.Boolean local5 = this._MenuMode == 4

		StunShared.UI.UIHelper.SetActive(parent_RelicSense, local5) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		UnityEngine.GameObject parent_RelicSense2 = _MapMenu2.Parent_RelicSense

		System.Boolean activeSelf = parent_RelicSense2.activeSelf

		if (activeSelf != False)
		    SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings

		    ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		    ProjectM.UI.MapMenu _MapMenu3 = this._MapMenu
		    ProjectM.UI.RelicMapping relicMapping = _MapMenu3.RelicMapping
		    StunLocalization.LocalizationKey lKey_ServerSetting_Plentiful = _MapMenu3.RelicMapping.LKey_ServerSetting_Plentiful

		    relicMapping.Set(lKey_ServerSetting_Plentiful) //(LocalizationKey localizationKey)
		    ProjectM.UI.MapMenu _MapMenu4 = this._MapMenu
		    LocalizedText settingDesc = _MapMenu4.RelicMapping.SettingDesc
		    StunLocalization.LocalizationKey lKey_ServerSetting_PlentifulDesc = _MapMenu4.RelicMapping.LKey_ServerSetting_PlentifulDesc

		    settingDesc.Set(lKey_ServerSetting_PlentifulDesc) //(LocalizationKey localizationKey)
		endif
        
		ProjectM.UI.MapMenuMode _MenuMode = this._MenuMode

		if (_MenuMode > 5)
            goto INSN_182859F4A
        endif
		parent_RelicSense2 += constant26
		ProjectM.UI.MapMenu _MapMenu5 = this._MapMenu
		StunLocalization.LocalizationKey noWaypointsHelpKey = _MapMenu5.NoWaypointsHelpKey

		UnityEngine.Color red = UnityEngine.Color.red
		ulong local31 = 0

		..ctor()

		this.ShowHelpText(noWaypointsHelpKey, local31) //(LocalizationKey localizationKey, Nullable`1 color)
		return
		ulong local34 = 0
		  = local31.

		this.ShowHelpText(local34, local34) //(LocalizationKey localizationKey, Nullable`1 color)
		ProjectM.UI.MapMenu _MapMenu6 = this._MapMenu
		ulong local37 = 0

		if (localPlayerExists != False)
            goto INSN_182859EE5
        endif
		ulong local39 = 0

		INSN_182859EE5:
		ulong local41 = 0

		this.HideHelpText()
		ProjectM.UI.MapMenu _MapMenu7 = this._MapMenu
		ulong local45 = 0

		INSN_182859F4A:
		ProjectM.UI.MapMenu _MapMenu8 = this._MapMenu
		LocalizedText helpText = _MapMenu8.HelpText

		UnityEngine.Transform transform = helpText.transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.GameObject gameObject = parent.gameObject
		ulong local56 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local56) //(GameObject gameObject, Boolean isActive)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void HideHelpText()
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		LocalizedText helpText = _MapMenu.HelpText

		UnityEngine.Transform transform = helpText.transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.GameObject gameObject = parent.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void ShowHelpText(StunLocalization.LocalizationKey localizationKey, System.Nullable`1<UnityEngine.Color> color)
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		LocalizedText helpText = _MapMenu.HelpText

		UnityEngine.Transform transform = helpText.transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.GameObject gameObject = parent.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		LocalizedText helpText2 = _MapMenu2.HelpText

		if ( != 0)

		    T value = .Value
		else

		    UnityEngine.Color white = UnityEngine.Color.white
		endif
        

		helpText2.SetColor()
		ProjectM.UI.MapMenu _MapMenu3 = this._MapMenu
		LocalizedText helpText3 = _MapMenu3.HelpText

		helpText3.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void DeleteCustomMapMarker()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DeleteMapMarkerEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		ProjectM.UISoundType removeMarkerSound = _MapMenu.RemoveMarkerSound
		ProjectM.UISoundMapping mapSoundMapping = _MapMenu.MapSoundMapping

		ProjectM.Audio.UIAudio.Play(mapSoundMapping, removeMarkerSound) //(UISoundMapping soundMapping, UISoundType soundType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Single CalcFitOnScreenScale(System.Single mapWidth, System.Single mapHeight, System.Single windowWidth, System.Single windowHeight)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (constant1 <= windowWidth)
		        return constant1
		    endif
            
		    return windowWidth



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.ValueTuple`2<System.Single,System.Single> AdjustZoomScale(ProjectM.Terrain.WorldZone zoneType, System.Single defaultScale)
		System.Int32 local3 = zoneType.value__

		ProjectM.UI.OffsetAndScale zoneOffsetAndScale = .GetZoneOffsetAndScale()
		System.Single scale = zoneOffsetAndScale.Scale

		if (this._ZoomAdjustData == 0)
		    defaultScale = scale
		else

		    [instruction error - managed method being called is null]

		    if (scale == 0)

		        if (defaultScale > 1)
		        endif
                
		    endif
            
		    System.Single zoomAdjust = this._ZoomAdjustData.ZoomAdjust

		    [instruction error - managed method being called is null]

		    if (scale != 0)
                goto INSN_18284FA80
            endif

		    if (defaultScale <= zoomAdjust)
                goto INSN_18284FA83
            endif

		    INSN_18284FA80:
		    zoomAdjust = defaultScale

		    INSN_18284FA83:
		    ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		    System.Single maxZoomScale = _MapMenu.MaxZoomScale
		    zoomAdjust = maxZoomScale

		    [instruction error - managed method being called is null]

		    if (_MapMenu != 0)
                goto INSN_18284FAAB
            endif

		    if (maxZoomScale <= zoomAdjust)
                goto INSN_18284FAAE
            endif

		    INSN_18284FAAB:
		    maxZoomScale = zoomAdjust
		endif
        
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale> _ZoneOffsets = this._ZoneOffsets

		_ZoneOffsets.set_Item()
		defaultScale = maxZoomScale

		..ctor()
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void AdjustPan(UnityEngine.RectTransform parentRect, UnityEngine.RectTransform mapRect, ProjectM.Terrain.WorldZone zoneType, System.Single defaultScale)
		ulong local5 = 0
		System.Int32 local6 = zoneType.value__

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		ProjectM.UI.OffsetAndScale zoneOffsetAndScale = local5.GetZoneOffsetAndScale()

		UnityEngine.Rect rect = local5.rect

		[instruction error - managed method being called is null]

		UnityEngine.Rect rect2 = local5.rect

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (rect2 == 0)

		    if (constant3 <= constant2)
		    else
		    endif
            
		    System.Single local19 =  * 0.75

		    UnityEngine.Rect rect3 = local5.rect

		    [instruction error - managed method being called is null]

		    UnityEngine.Rect rect4 = local5.rect

		    [instruction error - managed method being called is null]

		    if ( > constant7)
                goto INSN_18284F8A2
            endif

		    if (constant7 <= )
                goto INSN_18284F8A6
            endif

		    INSN_18284F8A2:

		    INSN_18284F8A6:

		    if ( > constant7)
                goto INSN_18284F8BB
            endif

		    if (constant7 <= )
                goto INSN_18284F8BE
            endif

		    INSN_18284F8BB:

		    INSN_18284F8BE:
		    System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale> _ZoneOffsets = this._ZoneOffsets

		    _ZoneOffsets.set_Item()
		    ulong local27 = 0

		    UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero
		    this._PanAdjust = constant7
		    this._PanAdjust.y = <PrivateImplementationDetails>.12D04472A8285260EA12FD3813CDFA9F2D2B548C

		    mapRect.set_anchoredPosition()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SetZoneOffsetAndScale(ProjectM.Terrain.WorldZone zoneType, ProjectM.UI.OffsetAndScale offsetAndScale)
		System.Int32 local3 = zoneType.value__
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale> _ZoneOffsets = this._ZoneOffsets
		System.Single scale = offsetAndScale.Scale

		_ZoneOffsets.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	ProjectM.UI.OffsetAndScale GetZoneOffsetAndScale(ProjectM.Terrain.WorldZone zoneType, System.Single defaultScale)
		  = zoneType.
		throw new System.NullReferenceException()

		if (local3 == 0)
		    ulong local4 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		      = zoneType.

		    local4.Add()

		    System.String string = System.String.Format()

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		  = zoneType.

		ProjectM.UI.OffsetAndScale item = .Item
		System.Single scale = item.Scale
		this. = scale
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	UnityEngine.Vector2 CalcTextureSize(System.Single mapWidth, System.Single mapHeight, System.Single zoomScale)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SendTeleportToWaypoint(ProjectM.Network.NetworkId fromWaypointId, ProjectM.Network.NetworkId targetWaypointId)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent>()

		this.HandleCloseMenu()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void TravelToNetherWorld_OnClick()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.TeleportEvents_ToServer/TeleportToNetherEvent>()

		this.HandleCloseMenu()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SetMapActive(System.Boolean active)
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		UnityEngine.RectTransform mapNode = _MapMenu.MapNode

		StunShared.UI.UIHelper.SetActive(mapNode, active) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		UnityEngine.RectTransform noMapNode = _MapMenu2.NoMapNode

		StunShared.UI.UIHelper.SetActive(noMapNode, active) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void SetMapActiveNoText()
		ProjectM.UI.MapMenu _MapMenu = this._MapMenu
		UnityEngine.RectTransform mapNode = _MapMenu.MapNode

		StunShared.UI.UIHelper.SetActive(mapNode, True) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.MapMenu _MapMenu2 = this._MapMenu
		UnityEngine.RectTransform noMapNode = _MapMenu2.NoMapNode
		ulong local7 = 0

		StunShared.UI.UIHelper.SetActive(noMapNode, local7) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Boolean TryGetZoneMapData(ProjectM.Terrain.TerrainManager terrainManager, UnityEngine.Texture2D& zoneMapTexture, Unity.Mathematics.float4x4& projectionMatrix, ProjectM.Terrain.WorldZone& zoneType)
		ulong local5 = 0
		zoneMapTexture. = local5
		ulong local8 = 0
		projectionMatrix.c0 = local8
		projectionMatrix. = local8
		projectionMatrix.c1 = local8
		projectionMatrix.c1.z = local8
		projectionMatrix.c2 = local8
		projectionMatrix.c2.z = local8
		projectionMatrix.c3 = local8
		projectionMatrix.c3.z = local8
		ProjectM.UI.MapMenuMode _MenuMode = this._MenuMode

		if (local8 == -6)

		    if (_MenuMode != 6)
		        System.Int32 1 = 1

		        Unity.Entities.Entity entity = this.FindZoneEntity(1) //(WorldZone zoneType)
		    else
		        ulong local12 = 0

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		        if (boolean == False)
                    goto INSN_1828588F6
                endif

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		          = component.

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		        System.Boolean boolean2 = .TryGetValue(terrainChunk, local5) //(TKey key, TValue& item)

		        if (boolean2 == False)
                    goto INSN_1828588F6
                endif

		        ProjectM.Terrain.TerrainChunkMetadata component2 = .GetComponent<ProjectM.Terrain.TerrainChunkMetadata>()
		          = component2.
		          = component2.

		        if (constant30 != 3)

		            if (constant30 != 2)
		            endif
                    

		            Unity.Entities.Entity entity2 = this.FindZoneEntity()
		        endif
                
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        System.Boolean boolean3 = Unity.Entities.Entity.op_Equality(entity2, entity2) //(Entity lhs, Entity rhs)

		        if (boolean3 != False)
                    goto INSN_182858901
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean4 = .HasComponent<ProjectM.Terrain.ManagedWorldZoneData>(entity2) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1828588F0
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Terrain.ManagedWorldZoneData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Terrain.ManagedWorldZoneData>(entityManager2, entity2) //(EntityManager manager, Entity entity)
		        UnityEngine.Texture2D mapTexture = componentData.MapTexture
		        zoneMapTexture. = mapTexture
		        Unity.Mathematics.float4x4 projectionMatrix = componentData.ProjectionMatrix
		        Unity.Mathematics.float4 float4 = componentData.ProjectionMatrix.c1
		        Unity.Mathematics.float4 float42 = componentData.ProjectionMatrix.c2
		        Unity.Mathematics.float4 float43 = componentData.ProjectionMatrix.c3
		        projectionMatrix.c0 = projectionMatrix
		        projectionMatrix.c1 = float4
		        projectionMatrix.c2 = float42
		        projectionMatrix.c3 = float43

		        INSN_1828588F0:

		        INSN_1828588F6:

		        INSN_182858901:
		        ulong local49 = 0
		        return local49
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Boolean TryGetPlayerChunk(ProjectM.Terrain.TerrainManager terrainManager, ProjectM.Terrain.TerrainChunk& terrainChunk, ProjectM.Terrain.WorldZone& zoneType)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		terrainChunk.ChunkCoordinate = local4

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		      = component.

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		    terrainChunk.ChunkCoordinate = terrainChunk
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		    System.Boolean boolean2 = .TryGetValue(terrainChunk, local4) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        ProjectM.Terrain.TerrainChunkMetadata component2 = .GetComponent<ProjectM.Terrain.TerrainChunkMetadata>()
		          = component2.
		          = component2.
		        zoneType.value__ = 0
		    else
		        ulong local25 = 0
		    endif
            
		    return local25
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	Unity.Entities.Entity FindZoneEntity(ProjectM.Terrain.TerrainChunk currentChunk, ProjectM.Terrain.WorldZone zoneType)
		System.Int32 local4 = zoneType.value__
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindPlayerZone_entityQuery = this.<>FindPlayerZone_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindPlayerZone_profilerMarker = this.<>FindPlayerZone_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone>(local10, <>FindPlayerZone_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_18285014E
        endif

		[instruction error - managed method being called is null]
		return local5

		INSN_18285014E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	Unity.Entities.Entity FindZoneEntity(ProjectM.Terrain.WorldZone zoneType)
		. = 18446744073709551614
		System.Int32 local2 = zoneType.value__
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindPlayerZone2_entityQuery = this.<>FindPlayerZone2_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindPlayerZone2_profilerMarker = this.<>FindPlayerZone2_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2>(local8, <>FindPlayerZone2_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_18284FFB2
        endif

		[instruction error - managed method being called is null]
		return local3

		INSN_18284FFB2:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._MapMenuContextEntriesCache = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void <OnStartRunning>b__43_0(Unity.Entities.Entity entity, ProjectM.UI.MapMenu/InitData& initData)
		this._MenuMode = constant1
		Unity.Entities.Entity targetWorkstation = initData.TargetWorkstation
		this._Target = targetWorkstation
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		this._InteractBuff = interactBuff

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void <OnStartRunning>b__43_1()

		this.HandleCloseMenu()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapMenu>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetMapMenu_LambdaJob0_entityQuery = constant53
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant59 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetMapMenu_LambdaJob0", {'constant59' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetMapMenu_LambdaJob0_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapMenu/InitData>()
		local22[0] = componentType2
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant76 = 1
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant75

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant76' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local28 = 1
		Unity.Entities.EntityQueryDesc[] local29 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local29[0] = entityQueryDesc3
		System.Int64 local32 = 2
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local33[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CryptSelection>()
		local33[1] = componentType4
		entityQueryDesc3.All = local33

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant96
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local43 = 0
		ulong local44 = 0
		System.Int32 constant106 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant106' (constant value of type System.UInt16)}, local43, local44) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.MapMenuMapper.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant108
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local50 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local50, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local51 = 0
		ulong local52 = 0
		System.Int32 constant114 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant114' (constant value of type System.UInt16)}, local51, local52) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr4
		System.Int64 local54 = 1
		Unity.Entities.EntityQueryDesc[] local55 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local55[0] = entityQueryDesc4
		System.Int64 local58 = 3
		Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local59[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local59[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneDiscoverableElement>()
		local59[2] = componentType7
		entityQueryDesc4.All = local59

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant136
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local66 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local66, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local67 = 0
		ulong local68 = 0
		System.Int32 constant142 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant142' (constant value of type System.UInt16)}, local67, local68) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr5
		System.Int64 local70 = 1
		Unity.Entities.EntityQueryDesc[] local71 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local71[0] = entityQueryDesc5
		System.Int64 local74 = 2
		Unity.Entities.ComponentType[] local75 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapRegionNameComponent>()
		local75[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local75[1] = componentType9
		entityQueryDesc5.All = local75

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob3_entityQuery = constant161
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local81 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local81, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local82 = 0
		ulong local83 = 0
		System.Int32 constant167 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant167' (constant value of type System.UInt16)}, local82, local83) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr6
		System.Int64 local85 = 1
		Unity.Entities.EntityQueryDesc[] local86 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local86[0] = entityQueryDesc6
		System.Int64 local89 = 2
		Unity.Entities.ComponentType[] local90 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorder>()
		local90[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorderEntry>()
		local90[1] = componentType11
		entityQueryDesc6.All = local90

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob4_entityQuery = constant186
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local96 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local96, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local97 = 0
		ulong local98 = 0
		System.Int32 constant192 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant192' (constant value of type System.UInt16)}, local97, local98) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr7

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.UI.MapMenuMapper.<>GetEntityQuery_ForOnUpdate_LambdaJob5_From()
		this.<>OnUpdate_LambdaJob5_entityQuery = constant194
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local104 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local104, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local105 = 0
		ulong local106 = 0
		System.Int32 constant200 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant200' (constant value of type System.UInt16)}, local105, local106) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr8
		System.Int64 local108 = 1
		Unity.Entities.EntityQueryDesc[] local109 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local109[0] = entityQueryDesc7
		System.Int64 local112 = 1
		Unity.Entities.ComponentType[] local113 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local113[0] = componentType12
		entityQueryDesc7.All = local113

		[instruction error - managed method being called is null]
		this.<>FindPlayerZone_entityQuery = constant216
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local118 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local118, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local122 = 0
		ulong local123 = 0
		System.Int32 constant226 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPlayerZone", {'constant226' (constant value of type System.UInt16)}, local122, local123) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPlayerZone_profilerMarker = intPtr9
		System.Int64 local125 = 1
		Unity.Entities.EntityQueryDesc[] local126 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local126[0] = entityQueryDesc8
		System.Int64 local129 = 1
		Unity.Entities.ComponentType[] local130 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local130[0] = componentType13
		entityQueryDesc8.All = local130

		[instruction error - managed method being called is null]
		this.<>FindPlayerZone2_entityQuery = constant242
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local135 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local135, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local139 = 0
		ulong local140 = 0
		System.Int32 constant252 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPlayerZone2", {'constant252' (constant value of type System.UInt16)}, local139, local140) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPlayerZone2_profilerMarker = intPtr10
		System.Int64 local142 = 1
		Unity.Entities.ComponentType[] local143 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local143[0] = componentType14

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_30 = constant260
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetMapMenu_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapMenu/InitData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CryptSelection>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconPosition>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnLocationSelector>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneDiscoverableElement>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapRegionNameComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorder>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorderEntry>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPlayerZone_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPlayerZone2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000E54$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Void Initialize$<>c__DisplayClass_FindPlayerZone_RunWithoutJobSystem_00000E8A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper
	static System.Void Initialize$<>c__DisplayClass_FindPlayerZone2_RunWithoutJobSystem_00000E93$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


