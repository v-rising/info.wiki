Type: SalvagestationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.SalvagestationSubMenu local5 = this._SalvagestationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.SalvagestationSubMenu local9 = this._SalvagestationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local10 = local9.InputInventorySelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = local9.OutputInventorySelectionGroup

		        if (local11 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ulong local6 = 0
		    ProjectM.InputFlag inputsDown = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		      = inputState.
		      = inputState.

		    _InventorySubMenu.HandleInput()
		endif
        
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu = this._SalvagestationSubMenu

		if (_SalvagestationSubMenu == 0)
            goto INSN_18274CE70
        endif
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		  = inputState.
		  = inputState.
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _SalvagestationSubMenu.InputInventorySelectionGroup

		inputInventorySelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _SalvagestationSubMenu.OutputInventorySelectionGroup

		outputInventorySelectionGroup.HandleInput()

		INSN_18274CE70:
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_18274CE97
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_18274CE97:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void OnCreate()
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		this._SalvageList = list
		ulong local2 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SalvagestationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant32
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local13[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local13[1] = componentType3

		[instruction error - managed method being called is null]
		this._GetItemDatasQuery = constant41
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local23[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local23[1] = componentType5

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant50

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu = this._SalvagestationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_SalvagestationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18274D2F9
        endif
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu2 = this._SalvagestationSubMenu

		UnityEngine.GameObject gameObject2 = _SalvagestationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_18274D2F9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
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

		..ctor(this, {'<OnStartRunning>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.SalvagestationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.SalvagestationMenu>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu = this._SalvagestationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _SalvagestationSubMenu.InputInventorySelectionGroup

		inputInventorySelectionGroup.ResetState()
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu2 = this._SalvagestationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _SalvagestationSubMenu2.OutputInventorySelectionGroup

		outputInventorySelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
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

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__19_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.SalvagestationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	ProjectM.Network.NetworkId GetInputInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.NetworkId componentData2 = this.GetComponentData<ProjectM.Network.NetworkId>(local16) //(Entity entity)
		        return componentData2
		    endif
            
		    ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty
		    return empty



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	ProjectM.Network.NetworkId GetOutputInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.NetworkId componentData2 = this.GetComponentData<ProjectM.Network.NetworkId>(local16) //(Entity entity)
		        return componentData2
		    endif
            
		    ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty
		    return empty



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	StunLocalization.LocalizationKey GetServantText(ProjectM.ServantType servantType)

		if (il2cppMethodInfo == 1)
		      = servantType.
		    this. = 
		    return this
		endif
        
		ulong local2 = 0
		this. = local2
		return this
		  = servantType.
		  = this.
		this. = local2
		return this
		  = servantType.
		  = this.
		this. = local2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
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
                goto INSN_18274C7FC
            endif

		    if (local12 == 0)
                goto INSN_18274C7EA
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18274C7EA
            endif
		    return local2

		    INSN_18274C7EA:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18274C7FC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.SalvagestationMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.SalvagestationMenuMapper/<>c__DisplayClass24_0()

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

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._SalvageStationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_0(Unity.Entities.Entity entity, ProjectM.UI.SalvagestationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_1(Unity.Entities.Entity entity, ProjectM.UI.SalvagestationMenu salvagestationMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = salvagestationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = salvagestationMenu.InventorySubMenu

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

		    func..ctor(this, {'<OnStartRunning>b__17_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__17_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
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
                goto INSN_18274E0E6
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_18274E0E6:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local55 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local55) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18274E188
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__17_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_18274E188:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu = this._SalvagestationSubMenu
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_SalvagestationSubMenu, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18274E581
        endif
		UnityEngine.RectTransform subMenusParent2 = salvagestationMenu.SubMenusParent
		ProjectM.UI.SalvagestationSubMenu salvagestationSubMenu = salvagestationMenu.SalvagestationSubMenu

		ProjectM.UI.SalvagestationSubMenu salvagestationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.SalvagestationSubMenu>(salvagestationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._SalvagestationSubMenu = salvagestationSubMenu2
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu2 = this._SalvagestationSubMenu

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.InitializeTooltip()
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu3 = this._SalvagestationSubMenu
		UnityEngine.UI.Button toggleButton_Active = _SalvagestationSubMenu3.ToggleButton_Active
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = toggleButton_Active.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<OnStartRunning>b__17_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu4 = this._SalvagestationSubMenu
		UnityEngine.UI.Button toggleButton_Inactive = _SalvagestationSubMenu4.ToggleButton_Inactive
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick4 = toggleButton_Inactive.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<OnStartRunning>b__17_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu5 = this._SalvagestationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _SalvagestationSubMenu5.InputInventorySelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__17_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(this, {'<OnStartRunning>b__17_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action2. = action2

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetInputInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local99 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetInputInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local103 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu6 = this._SalvagestationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _SalvagestationSubMenu6.OutputInventorySelectionGroup
		System.Action`1<System.Int32> action3 = new System.Action`1<System.Int32>()

		action3..ctor(this, {'<OnStartRunning>b__17_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action3. = action3
		System.Action`1<System.Int32> action4 = new System.Action`1<System.Int32>()

		action4..ctor(this, {'<OnStartRunning>b__17_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action4. = action4

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func6 = new System.Func`1<ProjectM.Network.NetworkId>()

		func6..ctor(this, {'GetOutputInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local111 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func7 = new System.Func`1<ProjectM.Network.NetworkId>()

		func7..ctor(this, {'GetOutputInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local115 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()

		INSN_18274E581:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._SalvagestationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager11 = base.EntityManager
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu7 = this._SalvagestationSubMenu
		Unity.Entities.Entity _SalvagestationSubMenuEntity = this._SalvagestationSubMenuEntity

		this.AddComponentObject(_SalvagestationSubMenuEntity, _SalvagestationSubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.SalvagestationSubMenuMapper/SalvagestationTarget>()
		ulong local139 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local139) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _SalvagestationSubMenuEntity2 = this._SalvagestationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _SalvagestationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_5()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)
		        return boolean2
		    endif
            
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		    return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_2()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Salvagestation componentData = .GetComponentData<ProjectM.Salvagestation>()
		Unity.Entities.Entity _Entity = componentData.OutputInventoryEntity._Entity
		System.Single progress = componentData.Progress
		ProjectM.SequenceGUID activeSequenceGuid = componentData.ActiveSequenceGuid

		System.Boolean boolean = .TryGetSyncedEntity(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		    ProjectM.EventHelper.TrySmartMergeItems(entityManager2, localPlayer, local1) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_6()

		UnityEngine.Debug.Log("Toggle Salvage!") //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleSalvage(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_7()

		UnityEngine.Debug.Log("Toggle Salvage!") //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleSalvage(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_8(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local18 = 0

		        Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		        System.Boolean boolean3 = ProjectM.EventHelper.TryMoveToInventory(entityManager3, local18, itemIndex, localPlayer, local21) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_9(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local8) //(Entity entity)
		    ulong local12 = 0

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local8) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.EventHelper.TrySplitItem(entityManager3, itemIndex, local12) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_10(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local18 = 0

		        Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		        System.Boolean boolean3 = ProjectM.EventHelper.TryMoveToInventory(entityManager3, local18, itemIndex, localPlayer, local21) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnStartRunning>b__17_11(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Salvagestation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Salvagestation componentData = this.GetComponentData<ProjectM.Salvagestation>(local8) //(Entity entity)
		    ulong local12 = 0

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local8) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.EventHelper.TrySplitItem(entityManager3, itemIndex, local12) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void <OnUpdate>b__19_0(Unity.Entities.Entity entity, ProjectM.UI.SalvagestationMenu menu)
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		System.Collections.Generic.List`1<InputContextEntry/Data> _SalvageStationContextEntriesCache = this._SalvageStationContextEntriesCache

		_SalvageStationContextEntriesCache.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.SalvagestationMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.SalvagestationMenuMapper/<>c__DisplayClass24_0()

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
		Unity.Entities.Entity returnEntity = enumeratorInstance.returnEntity
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu = this._SalvagestationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _SalvagestationSubMenu.InputInventorySelectionGroup

		System.Boolean boolean = inputInventorySelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = inputInventorySelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        System.Int64 local63 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            System.Int64 local67 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ulong local68 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		          = local68.

		        this..ctor(local68) //(T value)

		        System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		          = nullable.

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.UI.GameplayHelper.GetSalvageInfo()
		          = entityManager3.
		        System.Boolean local75 = orCreateSystem > 0
		        System.Boolean local76 = orCreateSystem <= 0
		        ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu2 = this._SalvagestationSubMenu
		        UnityEngine.Transform tooltipAnchor = _SalvagestationSubMenu2.TooltipAnchor
		        ProjectM.UI.FakeTooltip fakeTooltip = _SalvagestationSubMenu2.FakeTooltip

		        UnityEngine.Vector3 position = fakeTooltip.position
		        System.Single single = position.z
		          = single.
		        ulong local83 = 0

		        local83..ctor(localPlayer) //(T value)
		          = localPlayer.

		        local83..ctor(localPlayer) //(T value)

		        local83..ctor(returnEntity) //(T value)

		        if (orCreateSystem <= 0)
                    goto INSN_18274F4CC
                endif

		        INSN_18274F4CC:

		        if (local76 == False)
                    goto INSN_18274F50C
                endif
		        ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu3 = this._SalvagestationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip2 = _SalvagestationSubMenu3.FakeTooltip

		        System.String string = StunLocalization.Localization.Get()

		        INSN_18274F50C:
		        ulong local91 = 0

		        System.Boolean boolean3 = local4.SetTooltip()
		        local76 = boolean3
		        ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu4 = this._SalvagestationSubMenu
		        ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = _SalvagestationSubMenu4.BonusesSelectionGroup

		        System.Boolean boolean4 = bonusesSelectionGroup.TryGetHoveredEntry(local91) //(T& entry)

		        if (boolean4 == False)
                    goto INSN_18274FD82
                endif
		        System.Int64 local97 = 1
		          = boolean4.
		        StunLocalization.LocalizedKeyValue[] local98 = new StunLocalization.LocalizedKeyValue[1]

		        if ( == local4)
                    goto INSN_18274FB08
                endif
		        local97 += 224

		        T value = .Value

		        System.String string2 = StunLocalization.Localization.Get()
		    else
		        ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu5 = this._SalvagestationSubMenu
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _SalvagestationSubMenu5.OutputInventorySelectionGroup

		        System.Boolean boolean5 = outputInventorySelectionGroup.TryGetHoveredEntry()

		        if (boolean5 != False)
		              = boolean5.

		            System.Boolean boolean6 = outputInventorySelectionGroup.TryGetValue()

		            if (boolean6 != False)
		                ProjectM.UI.InventoryLocalizationKeys localizationKeys5 = menu.LocalizationKeys
		                System.Int32 2 = 2

		                ProjectM.UI.InputContextsCollection.AddActionToCache()
		                ProjectM.UI.InventoryLocalizationKeys localizationKeys6 = menu.LocalizationKeys
		                System.Int64 local115 = 0x80000000

		                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                if ( <= 1)
                            goto INSN_18274F831
                        endif
		                ProjectM.UI.InventoryLocalizationKeys localizationKeys7 = menu.LocalizationKeys
		                System.Int64 local119 = 0x10000000

		                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                INSN_18274F831:
		                ulong local120 = 0

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager
		                  = local120.

		                this..ctor(local120) //(T value)

		                System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable2 = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		                  = nullable2.

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                ProjectM.UI.GameplayHelper.GetSalvageInfo()
		                  = entityManager5.
		                System.Boolean local127 = orCreateSystem > 0
		                System.Boolean local128 = orCreateSystem <= 0
		                ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu6 = this._SalvagestationSubMenu
		                UnityEngine.Transform tooltipAnchor2 = _SalvagestationSubMenu6.TooltipAnchor
		                ProjectM.UI.FakeTooltip fakeTooltip3 = _SalvagestationSubMenu6.FakeTooltip

		                UnityEngine.Vector3 position2 = fakeTooltip3.position
		                System.Single single2 = position2.z
		                  = single2.
		                ulong local135 = 0

		                local135..ctor(localPlayer) //(T value)
		                  = localPlayer.

		                local135..ctor(localPlayer) //(T value)

		                local135..ctor(returnEntity) //(T value)

		                if (orCreateSystem <= 0)
                            goto INSN_18274F9C2
                        endif

		                INSN_18274F9C2:

		                if (local128 == False)
                            goto INSN_18274FA02
                        endif
		                ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu7 = this._SalvagestationSubMenu
		                ProjectM.UI.FakeTooltip fakeTooltip4 = _SalvagestationSubMenu7.FakeTooltip

		                System.String string3 = StunLocalization.Localization.Get()

		                INSN_18274FA02:
		                ulong local143 = 0

		                INSN_18274FB08:
		            endif
                    

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            System.Int32 32 = 32

		            System.Boolean boolean7 = .Set()
		            ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu8 = this._SalvagestationSubMenu
		            UnityEngine.RectTransform tooltipAnchor_Recipes = _SalvagestationSubMenu8.TooltipAnchor_Recipes
		            ProjectM.UI.FakeTooltip fakeTooltip5 = _SalvagestationSubMenu8.FakeTooltip
		            ulong local156 = 0

		            UnityEngine.Vector3 position3 = .position
		            ulong local158 = 0
		              = local156.
		            System.Single single3 = position3.z

		            System.Boolean boolean8 = fakeTooltip5.SetTooltip()

		            INSN_18274FD82:

		            if (local128 != False)
                        goto INSN_18274FDA8
                    endif
		            ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu9 = this._SalvagestationSubMenu
		            ProjectM.UI.FakeTooltip fakeTooltip6 = _SalvagestationSubMenu9.FakeTooltip

		            fakeTooltip6.DisableTooltip()

		            INSN_18274FDA8:
		            ProjectM.UI.SalvagestationSubMenu _SalvagestationSubMenu10 = this._SalvagestationSubMenu
		            ProjectM.UI.InputContextsCollection controllerInputContexts = _SalvagestationSubMenu10.ControllerInputContexts
		            StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		            System.Collections.Generic.List`1<InputContextEntry/Data> _SalvageStationContextEntriesCache2 = this._SalvageStationContextEntriesCache

		            entryGroup.RefreshEntries(_SalvageStationContextEntriesCache2) //(List`1 entryData)
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


