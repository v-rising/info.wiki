Type: ResearchstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ResearchstationSubMenu, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu

		    System.Boolean isHovered = _ResearchstationSubMenu2.IsHovered()

		    if (isHovered != False)
                goto INSN_1827417D1
            endif
		endif
        
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_InventorySubMenu, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1827417DE
        endif
		ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		System.Boolean isHovered2 = _InventorySubMenu2.IsHovered()

		if (isHovered2 == False)
            goto INSN_1827417DE
        endif

		INSN_1827417D1:

		INSN_1827417DE:

		if (local4 != 1)
            goto INSN_1827417E8
        endif

		INSN_1827417E8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext != False)

		    Unity.Entities.World world = base.World

		    ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)
		endif
        
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ResearchstationSubMenu, local9) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182741DF8
        endif
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu
		ProjectM.UI.SimpleStunButton button_Research = _ResearchstationSubMenu2.Button_Research

		if ( == 0)
            goto INSN_182741DF8
        endif

		UnityEngine.GameObject gameObject = button_Research.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy == False)
            goto INSN_182741DF8
        endif

		System.Boolean isInputDown = inputState.IsInputDown(0x20000000000000) //(InputFlag flag)

		if (isInputDown == False)
            goto INSN_182741DF8
        endif
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu3 = this._ResearchstationSubMenu
		ResearchEntry _SelectedReserach = _ResearchstationSubMenu3._SelectedReserach
		ulong local22 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_SelectedReserach, local22) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182741DF8
        endif
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu4 = this._ResearchstationSubMenu
		ResearchEntry _SelectedReserach2 = _ResearchstationSubMenu4._SelectedReserach

		if (boolean2 == True)
            goto INSN_182741DD0
        endif

		if (boolean2 == False)
            goto INSN_182741DD0
        endif

		if (boolean2 != True)
            goto INSN_182741DF8
        endif

		INSN_182741DD0:
		ulong local30 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryUnlockResearch(entityManager, local30, _Target, 1) //(EntityManager entityManager, PrefabGUID researchId, Entity target, Int32 amount)

		INSN_182741DF8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void ResearchButton_OnClick()
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ResearchEntry _SelectedReserach = _ResearchstationSubMenu._SelectedReserach
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SelectedReserach, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu
		    ResearchEntry _SelectedReserach2 = _ResearchstationSubMenu2._SelectedReserach

		    if (boolean != True)

		        if (boolean != False)

		            if (boolean != True)
                        goto INSN_182742706
                    endif
		        endif
                
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.Entity _Target = this._Target

		        ProjectM.EventHelper.TryUnlockResearch(entityManager, local12, _Target, 1) //(EntityManager entityManager, PrefabGUID researchId, Entity target, Int32 amount)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void DiscoverButton_OnClick()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryDiscoverReserach(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ResearchstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant21
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant30

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ResearchstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1827420F9
        endif
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu

		UnityEngine.GameObject gameObject2 = _ResearchstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_1827420F9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 519

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ResearchstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ResearchstationMenu>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryShareRefinement(entityManager, _Target) //(EntityManager entityManager, Entity target)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnResearchDisabled()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	ProjectM.PrefabGUID GetActiveResearchGUID()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = _ResearchstationSubMenu.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    if (local3 < )

		        System.Boolean boolean2 = .TryGetEntry(local3, local3) //(Int32 index, T& entry)

		        if ( == 0)
                    goto INSN_18274160B
                endif
		        local3 += 1
		    endwhile
            
		    goto INSN_1827416BB
            
		      = local3.
		    local3 += 1
		else
		    local3 += 1
		endif
        

		.Dispose()

		if (constant26 != 0)
            goto INSN_1827416C1
        endif

		if (local3 == 0)
            goto INSN_18274168D
        endif
		System.Int32 0x1000000 = 4294967295

		if ( != 128)
            goto INSN_18274168D
        endif
		return local3

		INSN_18274168D:
		ulong local12 = 0

		[instruction error - managed method being called is null]
		return local3
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1827416BB:
		throw new System.NullReferenceException()

		INSN_1827416C1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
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

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ResearchstationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass21_0()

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

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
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
                goto INSN_18274195C
            endif

		    if (local12 == 0)
                goto INSN_18274194A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18274194A
            endif
		    return local2

		    INSN_18274194A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18274195C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._ReserachstationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.ResearchstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.ResearchstationMenu reserachstationMenu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0 enumeratorInstance = new ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		enumeratorInstance.prefabCollectionSystem = orCreateSystem2
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local15) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.UI.InventorySubMenu inventorySubMenu = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(_InventorySubMenu, local15) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local19 = 0

		    ..ctor(local19) //(T value)
		    ulong local20 = 0
		    System.Int64 local21 = 0x80000000

		    ..ctor(local21) //(T value)
		    ulong local22 = 0
		    System.Int64 local23 = 0x80000000

		    ..ctor(local23) //(T value)
		    ulong local24 = 0
		    System.Int64 local25 = 0x10000000

		    ..ctor(local25) //(T value)
		    System.Int64 local26 = 0x20000000

		    ..ctor(local26) //(T value)
		    ulong local27 = 0
		    System.Int64 local28 = 0x8000000000000

		    ..ctor(local28) //(T value)
		    ulong local29 = 0
		    System.Int32 2 = 2

		    ..ctor()
		    ulong local30 = 0
		    System.Int64 local31 = 0x80000000

		    ..ctor(local31) //(T value)
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    _InventorySubMenu2.InitSettings()
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.PrefabCollectionSystem prefabCollectionSystem = enumeratorInstance.prefabCollectionSystem
		    ProjectM.GameDataSystem gameDataSystem = enumeratorInstance.gameDataSystem

		    fakeTooltip.InitializeTooltip(entityManager, gameDataSystem, prefabCollectionSystem, local4) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip != 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = enumeratorInstance.prefabCollectionSystem
		        ProjectM.GameDataSystem gameDataSystem2 = enumeratorInstance.gameDataSystem

		        abilityTooltip.InitializeTooltip(entityManager2, gameDataSystem2, prefabCollectionSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu4.SelfSortButton
		    ulong local56 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(selfSortButton, local56) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182742F0B
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu5.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_182742F0B:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu6.SmartMergeButton
		    ulong local67 = 0

		    smartMergeButton.interactable = local67
		endif
        
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ulong local70 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_ResearchstationSubMenu, local70) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_182743356
        endif

		ProjectM.UI.ResearchstationSubMenu researchstationSubMenu = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ResearchstationSubMenu>(_ResearchstationSubMenu, local70) //(T prefab, RectTransform anchor)
		this._ResearchstationSubMenu = researchstationSubMenu
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _ResearchstationSubMenu2.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		fakeTooltip2.InitializeTooltip()
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu3 = this._ResearchstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip3 = _ResearchstationSubMenu3.FakeTooltip
		System.Int32 5 = 5

		fakeTooltip3.SetPivot(5) //(PivotPresets pivotPresets)
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu4 = this._ResearchstationSubMenu
		System.Action onDisabled = _ResearchstationSubMenu4.OnDisabled
		System.Action action = new System.Action()

		action..ctor(this, {'OnResearchDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onDisabled, action) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_182743074
        endif

		if (delegate == 0)
            goto INSN_182743591
        endif

		INSN_182743074:
		_ResearchstationSubMenu4.OnDisabled = delegate
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu5 = this._ResearchstationSubMenu
		ProjectM.UI.SimpleStunButton button_Research = _ResearchstationSubMenu5.Button_Research
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = button_Research.m_OnClick

		m_OnClick2.RemoveAllListeners()
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu6 = this._ResearchstationSubMenu
		ProjectM.UI.SimpleStunButton button_Research2 = _ResearchstationSubMenu6.Button_Research
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = button_Research2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'ResearchButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu7 = this._ResearchstationSubMenu
		ProjectM.UI.SimpleStunButton button_Discover = _ResearchstationSubMenu7.Button_Discover
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = button_Discover.m_OnClick

		m_OnClick4.RemoveAllListeners()
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu8 = this._ResearchstationSubMenu
		ProjectM.UI.SimpleStunButton button_Discover2 = _ResearchstationSubMenu8.Button_Discover
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = button_Discover2.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'DiscoverButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu9 = this._ResearchstationSubMenu
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = _ResearchstationSubMenu9.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_18274330E
        endif
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_1 enumeratorInstance2 = new ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_1()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance
		enumeratorInstance2.cateogory = local3
		ResearchGroupEntry cateogory = enumeratorInstance2.cateogory
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> researchGridSelectionGroup = cateogory.ResearchGridSelectionGroup
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(enumeratorInstance2, {'<OnStartRunning>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action2. = action2
		ResearchGroupEntry cateogory2 = enumeratorInstance2.cateogory
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> researchGridSelectionGroup2 = cateogory2.ResearchGridSelectionGroup

		researchGridSelectionGroup2.ResetState()
		ResearchGroupEntry cateogory3 = enumeratorInstance2.cateogory
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> researchGridSelectionGroup3 = cateogory3.ResearchGridSelectionGroup
		ulong local124 = 0
		System.Int64 local125 = 1

		researchGridSelectionGroup3.SetFocused(local125, local124) //(Boolean focus, Direction direction)

		INSN_18274330E:

		.Dispose()

		if (local127 != 0)
            goto INSN_182743532
        endif

		INSN_182743356:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local132 = 0

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		.AddComponentObject(local132, local124) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.Entity entity2 = .CreateEntity()
		ulong local139 = 0

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		.AddComponentObject(local139, local124) //(Entity entity, Object componentData)
		ulong local142 = 0

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		System.Boolean boolean5 = .AddComponentData<ProjectM.UI.ResearchstationSubMenuMapper/ResearchstationTarget>(local142, local124) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(buffer) //(T elem)

		[instruction error - managed method being called is null]

		System.Int32 int322 = .Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void <OnUpdate>b__20_0(Unity.Entities.Entity entity, ProjectM.UI.ResearchstationMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		ulong local19 = 0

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
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent(entityManager, localPlayer, returnEntity, orCreateSystem, orCreateSystem2, localizationKeys) //(EntityManager entityManager, Entity localPlayerEntity, Entity localUserEntity, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, InventoryLocalizationKeys localizationKeys)
		System.Collections.Generic.List`1<InputContextEntry/Data> _ReserachstationContextEntriesCache = this._ReserachstationContextEntriesCache

		_ReserachstationContextEntriesCache.Clear()
		ulong local50 = 0
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = this._ResearchstationSubMenu
		ulong local52 = 0

		[instruction error - managed method being called is null]
		_ResearchstationSubMenu._HoveredReserach = entityManager
		ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = this._ResearchstationSubMenu
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = _ResearchstationSubMenu2.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.Boolean boolean2 = .TryGetHoveredEntry(local3) //(T& entry)

		    if (boolean2 != False)
		        ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu3 = this._ResearchstationSubMenu
		          = local3.
		        _ResearchstationSubMenu3._HoveredReserach = local3
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        ulong local61 = 0
		        StunLocalization.LocalizationKey selectKey = localizationKeys2.SelectKey
		        System.Int64 local64 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu4 = this._ResearchstationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip = _ResearchstationSubMenu4.FakeTooltip
		        System.Int32 5 = 5

		        fakeTooltip.SetPivot(5) //(PivotPresets pivotPresets)
		          = local3.

		        System.Boolean isActiveAndEnabled = fakeTooltip.isActiveAndEnabled

		        if (isActiveAndEnabled == False)
		            ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu5 = this._ResearchstationSubMenu
		            ProjectM.UI.FakeTooltip fakeTooltip2 = _ResearchstationSubMenu5.FakeTooltip

		            UnityEngine.RectTransform rect = local3.Rect
		            System.Int32 5 = 5

		            UnityEngine.Vector3 anchoredPosition = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		            System.Single single = anchoredPosition.z

		            UnityEngine.Vector3 left = UnityEngine.Vector3.left
		            System.Single single2 = left.z
		              = local3.
		            ulong local82 = 0

		            ..ctor(localPlayer) //(T value)
		            ulong local83 = 0
		              = local3.
		            ulong local84 = 0
		            ulong local85 = 0

		            System.Boolean boolean3 = fakeTooltip2.SetTooltip()
		        endif
                
		        ulong local95 = 0

		        .Dispose()

		        if (local94 != 0)
                    goto INSN_1827440E8
                endif
		          = local3.
		          = local3.

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		        if (boolean4 == False)
                    goto INSN_182743FBB
                endif
		          = boolean4.
		        ulong local99 = 0
		          = local94.
		        System.Int64 local100 = 0x20000000000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        INSN_182743FBB:
		        ulong local101 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        local94.UpdateTechTree()

		        if (local50 != 0)
                    goto INSN_182744036
                endif
		          = orCreateSystem.
		        ulong local103 = 0

		        [instruction error - managed method being called is null]

		        INSN_182744036:
		        RandomLocalizationKeys randomLocalizationKeys = orCreateSystem.RandomLocalizationKeys
		        StunLocalization.LocalizationKey itemCraftedKey = randomLocalizationKeys.ItemCraftedKey

		        itemCraftedKey.RefreshEntries(local103) //(List`1 entryData)
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1827440E8:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper
	System.Void OnCreateForCompiler()

		this.OnResearchDisabled()
		return


