Type: PrisonMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.PrisonSubMenu local5 = this._PrisonSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.PrisonSubMenu local9 = this._PrisonSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local10 = local9.ItemOutputGridSelectionGroup

		    if (local10 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0
		ProjectM.UI.PrisonSubMenu local3 = this._PrisonSubMenu
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean local6 = UnityEngine.Object.op_Inequality(local3, local5) //(Object x, Object y)

		if (local6 != False)
		    ProjectM.UI.PrisonSubMenu local7 = this._PrisonSubMenu
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> local8 = local7.RecipesGridSelectionGroup

		    if ( != local2)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrisonMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_PrisonSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180F890A9
        endif
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu2 = this._PrisonSubMenu

		UnityEngine.GameObject gameObject2 = _PrisonSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_180F890A9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 523

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PrisonMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PrisonMenu>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup = _PrisonSubMenu.ItemOutputGridSelectionGroup

		itemOutputGridSelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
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

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PrisonMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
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
                goto INSN_180F8848C
            endif

		    if (local12 == 0)
                goto INSN_180F8847A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_180F8847A
            endif
		    return local2

		    INSN_180F8847A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_180F8848C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.PrisonMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.PrisonMenuMapper/<>c__DisplayClass21_0()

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

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._PrisonContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.PrisonMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.PrisonMenu prisonMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = prisonMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = prisonMenu.InventorySubMenu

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
                goto INSN_180F89B7E
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_180F89B7E:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local55 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local55) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_180F89C20
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_180F89C20:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_PrisonSubMenu, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180F89EEE
        endif
		UnityEngine.RectTransform subMenusParent2 = prisonMenu.SubMenusParent
		ProjectM.UI.PrisonSubMenu prisonSubMenu = prisonMenu.PrisonSubMenu

		ProjectM.UI.PrisonSubMenu prisonSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.PrisonSubMenu>(prisonSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._PrisonSubMenu = prisonSubMenu2
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu2 = this._PrisonSubMenu

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.InitializeTooltip()
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu3 = this._PrisonSubMenu
		ProjectM.UI.SimpleStunButton button_Charm = _PrisonSubMenu3.Button_Charm
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = button_Charm.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<OnStartRunning>b__16_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu4 = this._PrisonSubMenu
		ProjectM.UI.SimpleStunButton button_Kill = _PrisonSubMenu4.Button_Kill
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = button_Kill.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<OnStartRunning>b__16_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu5 = this._PrisonSubMenu
		ProjectM.UI.SimpleStunButton button_Imprison = _PrisonSubMenu5.Button_Imprison
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = button_Imprison.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<OnStartRunning>b__16_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu6 = this._PrisonSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local103 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu7 = this._PrisonSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local109 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()

		INSN_180F89EEE:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._PrisonSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu8 = this._PrisonSubMenu
		Unity.Entities.Entity _PrisonSubMenuEntity = this._PrisonSubMenuEntity

		this.AddComponentObject(_PrisonSubMenuEntity, _PrisonSubMenu8) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.PrisonSubMenuMapper/PrisonTarget>()
		ulong local133 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local133) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _PrisonSubMenuEntity2 = this._PrisonSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _PrisonSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_5()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_6()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		ProjectM.PrefabGuidComponent prefabGUID_PrisonInteractBuff = _PrisonSubMenu.PrefabGUID_PrisonInteractBuff

		System.Int32 guidHash = prefabGUID_PrisonInteractBuff.GuidHash

		ProjectM.EventHelper.TryInteractWithPrisoner()

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_7()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local4 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		ProjectM.EventHelper.TryInteractWithPrisoner()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnStartRunning>b__16_8()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		ProjectM.PrefabGuidComponent prefabGUID_PrisonInteractBuff = _PrisonSubMenu.PrefabGUID_PrisonInteractBuff

		System.Int32 guidHash = prefabGUID_PrisonInteractBuff.GuidHash

		ProjectM.EventHelper.TryInteractWithPrisoner()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void <OnUpdate>b__18_0(Unity.Entities.Entity entity, ProjectM.UI.PrisonMenu menu)
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		System.Collections.Generic.List`1<InputContextEntry/Data> _PrisonContextEntriesCache = this._PrisonContextEntriesCache

		_PrisonContextEntriesCache.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = world2.GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		  = bufferFromEntity.

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.PrisonMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.PrisonMenuMapper/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		ulong local22 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = local22.Entities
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
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu = this._PrisonSubMenu
		UnityEngine.RectTransform tooltipAnchor_Recipes = _PrisonSubMenu.TooltipAnchor_Recipes

		UnityEngine.Vector3 position = f_E.position
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.PrisonSubMenu _PrisonSubMenu2 = this._PrisonSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup = _PrisonSubMenu2.ItemOutputGridSelectionGroup

		System.Boolean boolean = itemOutputGridSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = itemOutputGridSelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        System.Int64 local69 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            System.Int64 local73 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ulong local74 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		          = local74.

		        this..ctor(local74) //(T value)

		        System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		          = nullable.
		        ProjectM.UI.PrisonSubMenu _PrisonSubMenu3 = this._PrisonSubMenu
		        UnityEngine.Transform tooltipAnchor = _PrisonSubMenu3.TooltipAnchor
		        ProjectM.UI.FakeTooltip fakeTooltip = _PrisonSubMenu3.FakeTooltip

		        UnityEngine.Vector3 position2 = this.position
		        System.Single single = position2.z
		          = single.

		        this..ctor(localPlayer) //(T value)
		          = localPlayer.

		        this..ctor(localPlayer) //(T value)
		        ulong local86 = 0
		        ulong local87 = 0
		        Unity.Entities.EntityDataAccess* local88 = entityManager2.m_EntityDataAccess

		        System.Boolean boolean3 = fakeTooltip.SetTooltip()
		    endif
            
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu4 = this._PrisonSubMenu
		    GridSelectionEntry tortureInfoHovered = _PrisonSubMenu4.TortureInfoHovered

		    if (tortureInfoHovered.IsHovered == local4)
                goto INSN_180F8AD35
            endif
		    UnityEngine.Transform tooltipAnchor2 = _PrisonSubMenu4.TooltipAnchor
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _PrisonSubMenu4.FakeTooltip

		    UnityEngine.Vector3 position3 = tortureInfoHovered.position
		    ProjectM.UI.PrisonSubMenu prisonSubMenu = menu.PrisonSubMenu
		    UnityEngine.Sprite tortureSprite = prisonSubMenu.TortureSprite

		    System.String string = StunLocalization.Localization.Get()
		    ulong local105 = 0
		    ulong local106 = 0

		    System.Boolean boolean4 = fakeTooltip2.SetTooltip()
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu5 = this._PrisonSubMenu

		    INSN_180F8AD35:
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _PrisonSubMenu5.RecipesGridSelectionGroup

		    System.Boolean boolean5 = recipesGridSelectionGroup.TryGetHoveredEntry(local106) //(T& entry)

		    if (boolean5 == False)
                goto INSN_180F8B03C
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys5 = menu.LocalizationKeys
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    ulong local116 = 0

		    System.Boolean isActiveAndEnabled = .isActiveAndEnabled

		    if (isActiveAndEnabled == False)
                goto INSN_180F8AE22
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys6 = menu.LocalizationKeys
		    System.Int64 local121 = 0x1000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    INSN_180F8AE22:
		      = localizationKeys6.

		    System.Boolean boolean6 = local121.TryGetValue()

		    if (boolean6 == False)
                goto INSN_180F8B03C
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = local121.Item
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu6 = this._PrisonSubMenu
		    UnityEngine.Transform tooltipAnchor3 = _PrisonSubMenu6.TooltipAnchor
		    ProjectM.UI.FakeTooltip fakeTooltip3 = _PrisonSubMenu6.FakeTooltip

		    UnityEngine.Vector3 position4 = local121.position
		    ulong local130 = 0

		    ProjectM.RecipeOutputBuffer item2 = local121.Item
		    ulong local133 = 0

		    local121..ctor(localPlayer) //(T value)
		      = local133.
		    ulong local135 = 0
		    ulong local136 = 0
		    ProjectM.PrefabGUID local138 = item2.Guid

		    System.Boolean boolean7 = fakeTooltip3.SetTooltip()

		    INSN_180F8B03C:
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu7 = this._PrisonSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = _PrisonSubMenu7.BonusesSelectionGroup

		    System.Boolean boolean8 = bonusesSelectionGroup.TryGetHoveredEntry(local135) //(T& entry)

		    if (boolean8 == False)
                goto INSN_180F8B361
            endif
		    System.Int64 local143 = 1
		      = boolean8.
		    StunLocalization.LocalizedKeyValue[] local144 = new StunLocalization.LocalizedKeyValue[1]

		    if ( == local4)
                goto INSN_180F8B0E3
            endif
		    local143 += 224

		    T value = .Value

		    System.String string2 = StunLocalization.Localization.Get()

		    INSN_180F8B0E3:

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    ulong local151 = 0
		    local144[0] = constant113
		    local144[0] = local152
		    local144[0] = local153
		    local144[0] = local154

		    System.Boolean boolean9 = .Set(local151, local144) //(LocalizationKey key, LocalizedKeyValue[] values)
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu8 = this._PrisonSubMenu
		    UnityEngine.RectTransform tooltipAnchor_Recipes2 = _PrisonSubMenu8.TooltipAnchor_Recipes
		    ProjectM.UI.FakeTooltip fakeTooltip4 = _PrisonSubMenu8.FakeTooltip
		    ulong local160 = 0

		    UnityEngine.Vector3 position5 = .position
		    ulong local162 = 0
		      = local160.
		    System.Single single2 = position5.z

		    System.Boolean boolean10 = fakeTooltip4.SetTooltip()

		    INSN_180F8B361:

		    if (fakeTooltip4 != 0)
                goto INSN_180F8B387
            endif
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu9 = this._PrisonSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip5 = _PrisonSubMenu9.FakeTooltip

		    fakeTooltip5.DisableTooltip()

		    INSN_180F8B387:
		    ProjectM.UI.PrisonSubMenu _PrisonSubMenu10 = this._PrisonSubMenu
		    ProjectM.UI.InputContextsCollection controllerInputContexts = _PrisonSubMenu10.ControllerInputContexts
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		    System.Collections.Generic.List`1<InputContextEntry/Data> _PrisonContextEntriesCache2 = this._PrisonContextEntriesCache

		    entryGroup.RefreshEntries(_PrisonContextEntriesCache2) //(List`1 entryData)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


