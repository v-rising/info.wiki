Type: UseServantMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ServantInventorySubMenu, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu2 = this._ServantInventorySubMenu

		    System.Boolean isHovered = _ServantInventorySubMenu2.IsHovered()

		    if (isHovered != False)
                goto INSN_180FD65F1
            endif
		endif
        
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_InventorySubMenu, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180FD65FE
        endif
		ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		System.Boolean isHovered2 = _InventorySubMenu2.IsHovered()

		if (isHovered2 == False)
            goto INSN_180FD65FE
        endif

		INSN_180FD65F1:

		INSN_180FD65FE:

		if (local4 != 1)
            goto INSN_180FD6608
        endif

		INSN_180FD6608:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		      = inputState.
		      = inputState.

		    _InventorySubMenu.HandleInput()
		endif
        
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu

		if (_ServantInventorySubMenu == 0)
            goto INSN_180FD6AF3
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		  = inputState.
		  = inputState.

		_ServantInventorySubMenu.HandleInput()

		INSN_180FD6AF3:
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_180FD6B1A
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_180FD6B1A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UseServantMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ServantInventorySubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180FD6F19
        endif
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu2 = this._ServantInventorySubMenu

		UnityEngine.GameObject gameObject2 = _ServantInventorySubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_180FD6F19:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 504

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UseServantMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UseServantMenu>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = _ServantInventorySubMenu.ArmorSelectionGroup

		armorSelectionGroup.ResetState()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu2 = this._ServantInventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup2 = _ServantInventorySubMenu2.InventorySelectionGroup

		inventorySelectionGroup2.ResetState()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu3 = this._ServantInventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = _ServantInventorySubMenu3.GrimoireSelectionGroup

		grimoireSelectionGroup.ResetState()
		ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		_InventorySubMenu2.StartRunning()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu4 = this._ServantInventorySubMenu

		_ServantInventorySubMenu4.StartRunning()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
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

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UseServantMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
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
                goto INSN_180FD677C
            endif

		    if (local12 == 0)
                goto INSN_180FD676A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_180FD676A
            endif
		    return local2

		    INSN_180FD676A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_180FD677C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.UseServantMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.UseServantMenuMapper/<>c__DisplayClass20_0()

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

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._UseServantContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.UseServantMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.UseServantMenu menu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = menu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = menu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ulong local17 = 0
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local19 = 0

		    local17..ctor(local19) //(T value)

		    local17..ctor()

		    local17..ctor()

		    local17..ctor()

		    local17..ctor()

		    local17..ctor()
		    System.Int32 2 = 2

		    local17..ctor()

		    local17..ctor()

		    local17..ctor()
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local29 = 0

		    _InventorySubMenu2.InitSettings()
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local34 = 0

		    fakeTooltip.InitializeTooltip(entityManager, orCreateSystem, orCreateSystem2, local34) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip != 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ulong local39 = 0

		        abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu4.SelfSortButton
		    ulong local43 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(selfSortButton, local43) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_180FD7A2B
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu5.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener()

		    INSN_180FD7A2B:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu6.SmartMergeButton
		    ulong local54 = 0

		    smartMergeButton.interactable = local54
		endif
        
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu
		ulong local57 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_ServantInventorySubMenu, local57) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_180FD7CB6
        endif
		UnityEngine.RectTransform subMenusParent2 = menu.SubMenusParent
		ProjectM.UI.ServantInventorySubMenu servantInventorySubMenu = menu.ServantInventorySubMenu

		ProjectM.UI.ServantInventorySubMenu servantInventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ServantInventorySubMenu>(servantInventorySubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._ServantInventorySubMenu = servantInventorySubMenu2
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu2 = this._ServantInventorySubMenu

		..ctor()

		..ctor()

		..ctor()

		..ctor()

		..ctor()
		System.Func`1<Unity.Entities.Entity> func4 = new System.Func`1<Unity.Entities.Entity>()

		func4..ctor(this, {'<OnStartRunning>b__16_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<Unity.Entities.Entity> func5 = new System.Func`1<Unity.Entities.Entity>()

		func5..ctor(this, {'<OnStartRunning>b__16_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<Unity.Entities.Entity> func6 = new System.Func`1<Unity.Entities.Entity>()

		func6..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local68 = 0

		_ServantInventorySubMenu2.InitSettings()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu3 = this._ServantInventorySubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _ServantInventorySubMenu3.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ulong local73 = 0

		fakeTooltip2.InitializeTooltip()

		INSN_180FD7CB6:

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._ServantInventorySubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu4 = this._ServantInventorySubMenu
		Unity.Entities.Entity _ServantInventorySubMenuEntity = this._ServantInventorySubMenuEntity

		this.AddComponentObject(_ServantInventorySubMenuEntity, _ServantInventorySubMenu4) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.AddComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>()
		ulong local98 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local98) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _ServantInventorySubMenuEntity2 = this._ServantInventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _ServantInventorySubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_5()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_6()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void <OnUpdate>b__18_0(Unity.Entities.Entity entity, ProjectM.UI.UseServantMenu menu)
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		System.Collections.Generic.List`1<InputContextEntry/Data> _UseServantContextEntriesCache = this._UseServantContextEntriesCache

		_UseServantContextEntriesCache.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.UseServantMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.UseServantMenuMapper/<>c__DisplayClass20_0()

		enumeratorInstance..ctor()
		ulong local20 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = local20.Entities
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
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu = this._ServantInventorySubMenu

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys

		_ServantInventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu2 = this._ServantInventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = _ServantInventorySubMenu2.ArmorSelectionGroup

		System.Boolean boolean = armorSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = armorSelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		        System.Int64 local66 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys5 = menu.LocalizationKeys
		            System.Int64 local70 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ulong local71 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		          = local71.

		        this..ctor(local71) //(T value)

		        System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		          = nullable.
		        ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu3 = this._ServantInventorySubMenu
		        UnityEngine.Transform tooltipAnchor_Gear = _ServantInventorySubMenu3.TooltipAnchor_Gear
		        ProjectM.UI.FakeTooltip fakeTooltip = _ServantInventorySubMenu3.FakeTooltip

		        UnityEngine.Vector3 position = this.position
		          = position.

		        this..ctor(localPlayer) //(T value)
		          = localPlayer.

		        this..ctor(localPlayer) //(T value)
		        ulong local83 = 0
		        ulong local84 = 0
		        Unity.Entities.EntityDataAccess* local85 = entityManager3.m_EntityDataAccess
		    endif
            
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu4 = this._ServantInventorySubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = _ServantInventorySubMenu4.GrimoireSelectionGroup

		    System.Boolean boolean3 = grimoireSelectionGroup.TryGetHoveredEntry()

		    if (boolean3 == False)
                goto INSN_180FD89A9
            endif
		      = boolean3.

		    System.Boolean boolean4 = grimoireSelectionGroup.TryGetValue()

		    if (boolean4 == False)
                goto INSN_180FD89A9
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys6 = menu.LocalizationKeys
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys7 = menu.LocalizationKeys
		    System.Int64 local99 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    if ( <= 1)
                goto INSN_180FD87D2
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys8 = menu.LocalizationKeys
		    System.Int64 local103 = 0x10000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    INSN_180FD87D2:
		    ulong local104 = 0

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		      = local104.

		    this..ctor(local104) //(T value)

		    System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable2 = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		      = nullable2.
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu5 = this._ServantInventorySubMenu
		    UnityEngine.Transform tooltipAnchor_Gear2 = _ServantInventorySubMenu5.TooltipAnchor_Gear
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _ServantInventorySubMenu5.FakeTooltip

		    UnityEngine.Vector3 position2 = this.position
		    System.Single single = position2.z
		      = position2.

		    this..ctor(localPlayer) //(T value)
		      = localPlayer.

		    this..ctor(localPlayer) //(T value)
		    ulong local116 = 0
		    ulong local117 = 0
		    Unity.Entities.EntityDataAccess* local118 = entityManager4.m_EntityDataAccess

		    INSN_180FD89A9:
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu6 = this._ServantInventorySubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = _ServantInventorySubMenu6.WeaponSelectionGroup

		    System.Boolean boolean5 = weaponSelectionGroup.TryGetHoveredEntry()

		    if (boolean5 == False)
                goto INSN_180FD8C54
            endif
		      = single.
		      = boolean5.

		    System.Boolean boolean6 = weaponSelectionGroup.TryGetValue()

		    if (boolean6 == False)
                goto INSN_180FD8C54
            endif
		    LocalizedText salvageListHeader = fakeTooltip2.SalvageListHeader
		      = salvageListHeader.
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    LocalizedText salvageListHeader2 = fakeTooltip2.SalvageListHeader
		    System.Int64 local130 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    if ( <= 1)
                goto INSN_180FD8B1D
            endif
		    LocalizedText salvageListHeader3 = fakeTooltip2.SalvageListHeader
		    System.Int64 local134 = 0x10000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    INSN_180FD8B1D:
		    ulong local135 = 0

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		      = local135.

		    this..ctor(local135) //(T value)

		    System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable3 = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		      = nullable3.
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu7 = this._ServantInventorySubMenu
		    UnityEngine.Transform tooltipAnchor_Gear3 = _ServantInventorySubMenu7.TooltipAnchor_Gear
		    ProjectM.UI.FakeTooltip fakeTooltip3 = _ServantInventorySubMenu7.FakeTooltip

		    UnityEngine.Vector3 position3 = this.position
		    System.Single single2 = position3.z
		      = position3.

		    this..ctor(localPlayer) //(T value)
		      = localPlayer.

		    this..ctor(localPlayer) //(T value)

		    INSN_180FD8C54:
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu8 = this._ServantInventorySubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _ServantInventorySubMenu8.InventorySelectionGroup

		    System.Boolean boolean7 = inventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean7 == False)
                goto INSN_180FD8EFF
            endif
		      = single2.
		      = boolean7.

		    System.Boolean boolean8 = inventorySelectionGroup.TryGetValue()

		    if (boolean8 == False)
                goto INSN_180FD8EFF
            endif
		    LocalizedText salvageListHeader4 = fakeTooltip3.SalvageListHeader
		      = salvageListHeader4.
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    LocalizedText salvageListHeader5 = fakeTooltip3.SalvageListHeader
		    System.Int64 local159 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    if ( <= 1)
                goto INSN_180FD8DC8
            endif
		    LocalizedText salvageListHeader6 = fakeTooltip3.SalvageListHeader
		    System.Int64 local163 = 0x10000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    INSN_180FD8DC8:
		    ulong local164 = 0

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		      = local164.

		    this..ctor(local164) //(T value)

		    System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable4 = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		      = nullable4.
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu9 = this._ServantInventorySubMenu
		    UnityEngine.Transform tooltipAnchor_Inventory = _ServantInventorySubMenu9.TooltipAnchor_Inventory
		    ProjectM.UI.FakeTooltip fakeTooltip4 = _ServantInventorySubMenu9.FakeTooltip

		    UnityEngine.Vector3 position4 = this.position
		      = position4.

		    this..ctor(localPlayer) //(T value)
		      = localPlayer.

		    this..ctor(localPlayer) //(T value)

		    INSN_180FD8EFF:
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu10 = this._ServantInventorySubMenu
		    GridSelectionEntry perkHover_BloodType = _ServantInventorySubMenu10.PerkHover_BloodType

		    if (perkHover_BloodType.IsHovered != local4)
                goto INSN_180FD94B0
            endif
		    GridSelectionEntry perkHover_Faction = _ServantInventorySubMenu10.PerkHover_Faction

		    if (perkHover_Faction.IsHovered != local4)
                goto INSN_180FD9469
            endif
		    GridSelectionEntry hover_Status = _ServantInventorySubMenu10.Hover_Status

		    if (hover_Status.IsHovered == local4)
                goto INSN_180FD917C
            endif
		    ProjectM.ManagedMissionInjureDataAsset _ManagedMissionInjureDataAsset = _ServantInventorySubMenu10._ManagedMissionInjureDataAsset

		    if (_ManagedMissionInjureDataAsset == 0)
                goto INSN_180FD917C
            endif
		    UnityEngine.Transform tooltipAnchor_Gear4 = _ServantInventorySubMenu10.TooltipAnchor_Gear
		    ProjectM.UI.FakeTooltip fakeTooltip5 = _ServantInventorySubMenu10.FakeTooltip

		    UnityEngine.Vector3 position5 = hover_Status.position
		    ProjectM.UI.ServantInventorySubMenu _ServantInventorySubMenu11 = this._ServantInventorySubMenu

		    System.String string = .ToString()

		    System.String string2 = StunLocalization.Localization.Get()
		    ulong local197 = 0
		    ulong local198 = 0

		    System.Boolean boolean9 = fakeTooltip5.SetTooltip()

		    INSN_180FD917C:
		      = boolean9.

		    if ( != local4)
                goto INSN_180FD9419
            endif
		      = boolean9.

		    if ( != local4)
                goto INSN_180FD93C9
            endif
		      = boolean9.

		    if ( == local4)
                goto INSN_180FD962B
            endif
		      = boolean9.
		      = boolean9.



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseServantMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


