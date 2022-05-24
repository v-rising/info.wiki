Type: RepairstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.RepairstationSubMenu local5 = this._RepairstationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.RepairstationSubMenu local9 = this._RepairstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> local10 = local9.RequirementsGridSelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = local9.ItemGridSelectionGroup

		        if (local11 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu = this._RepairstationSubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_RepairstationSubMenu, local4) //(Object x, Object y)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ulong local10 = 0
		    ProjectM.InputFlag inputsDown = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		    System.Single single = inputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		    System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = inputState.
		      = inputState.

		    _InventorySubMenu.HandleInput()
		endif
        
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_18273BD95
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_18273BD95:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RepairstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant27
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local12[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local12[1] = componentType3

		[instruction error - managed method being called is null]
		this._GetItemDatasQuery = constant36
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local22[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local22[1] = componentType5

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant45

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu = this._RepairstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_RepairstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18273C189
        endif
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu2 = this._RepairstationSubMenu

		UnityEngine.GameObject gameObject2 = _RepairstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_18273C189:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 503

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.RepairstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.RepairstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopInteractingWithObjectEvent>()
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Audio.StationSounds.PlayCloseSound(entityManager3, _Target) //(EntityManager entityManager, Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.RepairstationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.RepairstationMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.RepairstationMenuMapper/<>c__DisplayClass19_0()

		enumeratorInstance..ctor()
		ulong local5 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithAll<ProjectM.Network.LocalUser>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		Unity.Entities.EntityQueryBuilder/F_E f_E = new Unity.Entities.EntityQueryBuilder/F_E()

		f_E..ctor(enumeratorInstance, {'<GetLocalUser>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach(f_E) //(F_E action)
		Unity.Entities.Entity returnEntity = enumeratorInstance.returnEntity
		return returnEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_18273B9CC
            endif

		    if (local12 == 0)
                goto INSN_18273B9BA
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18273B9BA
            endif
		    return local2

		    INSN_18273B9BA:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18273B9CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._RepairstationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.RepairstationMenu/InitData& initData)
		this._Target = constant1
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		this._InteractBuff = interactBuff

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Audio.StationSounds.PlayOpenSound(entityManager, _Target) //(EntityManager entityManager, Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.RepairstationMenu repairstationMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = repairstationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = repairstationMenu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local19 = 0

		    ..ctor(local19) //(T value)

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()
		    System.Int32 2 = 2

		    ..ctor()

		    ..ctor()

		    ..ctor()
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__16_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local30 = 0

		    _InventorySubMenu2.InitSettings()
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local35 = 0

		    fakeTooltip.InitializeTooltip(entityManager, orCreateSystem, orCreateSystem2, local35) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip != 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu4.SmartMergeButton
		    ulong local44 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(smartMergeButton, local44) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18273CC1A
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_18273CC1A:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local55 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local55) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18273CCBC
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_18273CCBC:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu = this._RepairstationSubMenu
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_RepairstationSubMenu, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18273CF20
        endif
		UnityEngine.RectTransform subMenusParent2 = repairstationMenu.SubMenusParent
		ProjectM.UI.RepairstationSubMenu repairstationSubMenu = repairstationMenu.RepairstationSubMenu

		ProjectM.UI.RepairstationSubMenu repairstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.RepairstationSubMenu>(repairstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._RepairstationSubMenu = repairstationSubMenu2
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu2 = this._RepairstationSubMenu

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.InitializeTooltip()
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu3 = this._RepairstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemGridSelectionGroup = _RepairstationSubMenu3.ItemGridSelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__16_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu4 = this._RepairstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local88 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu5 = this._RepairstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local94 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu6 = this._RepairstationSubMenu
		UnityEngine.UI.Button restoreButton = _RepairstationSubMenu6.RestoreButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = restoreButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<OnStartRunning>b__16_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)

		INSN_18273CF20:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._RepairstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu7 = this._RepairstationSubMenu
		Unity.Entities.Entity _RepairstationSubMenuEntity = this._RepairstationSubMenuEntity

		this.AddComponentObject(_RepairstationSubMenuEntity, _RepairstationSubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.RepairstationSubMenuMapper/WorkstationTarget>()
		ulong local124 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local124) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _RepairstationSubMenuEntity2 = this._RepairstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _RepairstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_5()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_6(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.TryTakeItem(entityManager, itemIndex, _Target, localPlayer) //(EntityManager entityManager, Int32 index, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnStartRunning>b__16_7()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryRestoreStation(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void <OnUpdate>b__18_0(Unity.Entities.Entity entity, ProjectM.UI.RepairstationMenu menu)
		System.Collections.Generic.List`1<InputContextEntry/Data> _RepairstationContextEntriesCache = this._RepairstationContextEntriesCache
		ulong local5 = 0

		_RepairstationContextEntriesCache.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.RepairstationMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.RepairstationMenuMapper/<>c__DisplayClass19_0()

		enumeratorInstance..ctor()
		ulong local18 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = local18.Entities
		System.Int32 128 = 128
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithAll<ProjectM.Network.LocalUser>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		Unity.Entities.EntityQueryBuilder/F_E f_E = new Unity.Entities.EntityQueryBuilder/F_E()

		f_E..ctor(enumeratorInstance, {'<GetLocalUser>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		f_E.ForEach(f_E) //(F_E action)
		Unity.Entities.Entity returnEntity = enumeratorInstance.returnEntity
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent(entityManager, localPlayer, returnEntity, orCreateSystem, orCreateSystem2, localizationKeys) //(EntityManager entityManager, Entity localPlayerEntity, Entity localUserEntity, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, InventoryLocalizationKeys localizationKeys)
		ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu = this._RepairstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemGridSelectionGroup = _RepairstationSubMenu.ItemGridSelectionGroup

		System.Boolean boolean = itemGridSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		    System.Int64 local57 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    System.Boolean boolean2 = local57.TryGetValue()

		    if (boolean2 != False)
		        ulong local62 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = this.GetBuffer<ProjectM.RecipeOutputBuffer>(local62) //(Entity entity)

		        System.Int32 length = this.Length

		        if (length > 0)
		            ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu2 = this._RepairstationSubMenu
		            UnityEngine.Transform tooltipAnchor = _RepairstationSubMenu2.TooltipAnchor
		            ProjectM.UI.FakeTooltip fakeTooltip = _RepairstationSubMenu2.FakeTooltip

		            UnityEngine.Vector3 position = this.position
		            ulong local71 = 0
		            System.Single single = position.z

		            ProjectM.RecipeOutputBuffer item = this.Item

		            this..ctor(localPlayer) //(T value)
		            ulong local75 = 0
		            ulong local77 = 0
		            ProjectM.PrefabGUID local78 = item.Guid

		            System.Boolean boolean3 = fakeTooltip.SetTooltip()

		            if (boolean3 != False)
                        goto INSN_18273D846
                    endif
		        endif
                
		        ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu3 = this._RepairstationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip2 = _RepairstationSubMenu3.FakeTooltip

		        fakeTooltip2.DisableTooltip()

		        INSN_18273D846:
		        ProjectM.UI.RepairstationSubMenu _RepairstationSubMenu4 = this._RepairstationSubMenu
		        ProjectM.UI.InputContextsCollection controllerInputContexts = _RepairstationSubMenu4.ControllerInputContexts
		        StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		        System.Collections.Generic.List`1<InputContextEntry/Data> _RepairstationContextEntriesCache2 = this._RepairstationContextEntriesCache

		        entryGroup.RefreshEntries(_RepairstationContextEntriesCache2) //(List`1 entryData)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


