Type: UnitSpawnerstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.UnitSpawnerstationSubMenu local5 = this._UnitSpawnerstationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.UnitSpawnerstationSubMenu local9 = this._UnitSpawnerstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> local10 = local9.RecipesSelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = local9.InputInventorySelectionGroup

		        if (local11 != 0)

		            if ( < 0)
		            endif
                    
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local12 = local9.OutputInventorySelectionGroup

		            if (local12 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu = this._UnitSpawnerstationSubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_UnitSpawnerstationSubMenu, local4) //(Object x, Object y)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local7 = 0

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ProjectM.InputFlag inputsDown = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		      = inputState.
		      = inputState.

		    _InventorySubMenu.HandleInput()
		endif
        
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu2 = this._UnitSpawnerstationSubMenu

		if (_UnitSpawnerstationSubMenu2 == 0)
            goto INSN_1827CD4CE
        endif
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		  = inputState.
		  = inputState.
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup = _UnitSpawnerstationSubMenu2.RecipesSelectionGroup

		recipesSelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup2 = _UnitSpawnerstationSubMenu2.RecipesSelectionGroup
		  = recipesSelectionGroup2.

		System.Boolean boolean2 = recipesSelectionGroup2.TryGetEntry(local7, local7) //(Int32 index, T& entry)

		if (boolean2 == False)
            goto INSN_1827CD4B5
        endif

		recipesSelectionGroup2.HandleInput()

		INSN_1827CD4B5:
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup3 = _UnitSpawnerstationSubMenu2.RecipesSelectionGroup
		local7 += 1

		INSN_1827CD4CE:
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_1827CD4F5
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_1827CD4F5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UnitSpawnerstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu = this._UnitSpawnerstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_UnitSpawnerstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1827CD909
        endif
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu2 = this._UnitSpawnerstationSubMenu

		UnityEngine.GameObject gameObject2 = _UnitSpawnerstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_1827CD909:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 512

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UnitSpawnerstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UnitSpawnerstationMenu>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryShareUnitspawnerRecipes(entityManager, _Target) //(EntityManager entityManager, Entity target)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu = this._UnitSpawnerstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _UnitSpawnerstationSubMenu.InputInventorySelectionGroup

		inputInventorySelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass18_0 enumeratorInstance = new ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass18_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeRequirementBuffer>()
		enumeratorInstance.getRequirements = constant14
		  = bufferFromEntity.
		enumeratorInstance. = 
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = _GameDataSystem.<RecipeHashLookupMap>k__BackingField
		enumeratorInstance.recipeHashLookupMap = RecipeHashLookupMap

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UnitSpawnerstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass19_0()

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

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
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
                goto INSN_1827CCEAC
            endif

		    if (local12 == 0)
                goto INSN_1827CCE9A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_1827CCE9A
            endif
		    return local2

		    INSN_1827CCE9A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_1827CCEAC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._UnitSpawnerStationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.UnitSpawnerstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.UnitSpawnerstationMenu stationMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = stationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = stationMenu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local19 = 0

		    ..ctor(local19) //(T value)
		    System.Int64 local21 = 0x80000000

		    ..ctor(local21) //(T value)
		    System.Int64 local23 = 0x80000000

		    ..ctor(local23) //(T value)
		    System.Int64 local25 = 0x10000000

		    ..ctor(local25) //(T value)
		    System.Int64 local26 = 0x20000000

		    ..ctor(local26) //(T value)
		    System.Int64 local28 = 0x8000000000000

		    ..ctor(local28) //(T value)
		    System.Int32 2 = 2

		    ..ctor()
		    System.Int64 local31 = 0x80000000

		    ..ctor(local31) //(T value)
		    System.Int64 local33 = 1

		    ..ctor(local33) //(T value)
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__16_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local37 = 0

		    _InventorySubMenu2.InitSettings()
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local42 = 0

		    fakeTooltip.InitializeTooltip(entityManager, orCreateSystem, orCreateSystem2, local42) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip != 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu4.SmartMergeButton
		    ulong local51 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(smartMergeButton, local51) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1827CE4D2
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_1827CE4D2:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local62 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local62) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1827CE574
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_1827CE574:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton
		    System.Int64 local73 = 1

		    smartMergeButton3.interactable = local73
		endif
        
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu = this._UnitSpawnerstationSubMenu
		ulong local76 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_UnitSpawnerstationSubMenu, local76) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1827CE868
        endif
		UnityEngine.RectTransform subMenusParent2 = stationMenu.SubMenusParent
		ProjectM.UI.UnitSpawnerstationSubMenu unitSpawnerstationSubMenu = stationMenu.UnitSpawnerstationSubMenu

		ProjectM.UI.UnitSpawnerstationSubMenu unitSpawnerstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.UnitSpawnerstationSubMenu>(unitSpawnerstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._UnitSpawnerstationSubMenu = unitSpawnerstationSubMenu2
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu2 = this._UnitSpawnerstationSubMenu

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.InitializeTooltip()
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu3 = this._UnitSpawnerstationSubMenu
		UnityEngine.UI.Button toggleButton = _UnitSpawnerstationSubMenu3.ToggleButton
		UnityEngine.Events.UnityAction <>9__16_6 = ProjectM.UI.UnitSpawnerstationMenuMapper/<>c.<>9__16_6

		if (<>9__16_6 != 0)
            goto INSN_1827CE722
        endif
		ProjectM.UI.UnitSpawnerstationMenuMapper/<>c <>c = ProjectM.UI.UnitSpawnerstationMenuMapper/<>c.<>9
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(<>c, {'<OnStartRunning>b__16_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.UnitSpawnerstationMenuMapper/<>c.<>9 = unityAction3

		INSN_1827CE722:

		<>c.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu4 = this._UnitSpawnerstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _UnitSpawnerstationSubMenu4.InputInventorySelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__16_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(this, {'<OnStartRunning>b__16_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action2. = action2

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local103 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local107 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()

		INSN_1827CE868:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._UnitSpawnerstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu5 = this._UnitSpawnerstationSubMenu
		Unity.Entities.Entity _UnitSpawnerstationSubMenuEntity = this._UnitSpawnerstationSubMenuEntity

		this.AddComponentObject(_UnitSpawnerstationSubMenuEntity, _UnitSpawnerstationSubMenu5) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.UnitSpawnerstationSubMenuMapper/UnitSpawnerstationTarget>()
		ulong local131 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local131) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _UnitSpawnerstationSubMenuEntity2 = this._UnitSpawnerstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _UnitSpawnerstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_5()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_7(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.TryTakeItem(entityManager, itemIndex, _Target, localPlayer) //(EntityManager entityManager, Int32 index, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void <OnStartRunning>b__16_8(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySplitItem(entityManager, itemIndex, _Target) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


