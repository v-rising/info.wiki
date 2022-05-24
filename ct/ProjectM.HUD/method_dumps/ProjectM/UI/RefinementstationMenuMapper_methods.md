Type: RefinementstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = this._RefinementstationSubMenu
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_RefinementstationSubMenu, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu2 = this._RefinementstationSubMenu

		    System.Boolean isHovered = _RefinementstationSubMenu2.IsHovered()

		    if (isHovered != False)
                goto INSN_18278E6A1
            endif
		endif
        
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_InventorySubMenu, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18278E6AE
        endif
		ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		System.Boolean isHovered2 = _InventorySubMenu2.IsHovered()

		if (isHovered2 == False)
            goto INSN_18278E6AE
        endif

		INSN_18278E6A1:

		INSN_18278E6AE:

		if (local4 != 1)
            goto INSN_18278E6B8
        endif

		INSN_18278E6B8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ulong local6 = 0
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
        
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = this._RefinementstationSubMenu

		if (_RefinementstationSubMenu == 0)
            goto INSN_18278EF4B
        endif
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		System.Single single3 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		_RefinementstationSubMenu.HandleInput()

		INSN_18278EF4B:
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_18278EF72
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_18278EF72:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void OnCreate()
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		this._RecipeRequirements = list
		ulong local2 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RefinementstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = this._RefinementstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_RefinementstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18278F3B9
        endif
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu2 = this._RefinementstationSubMenu

		UnityEngine.GameObject gameObject2 = _RefinementstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_18278F3B9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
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

		.ForEach<ProjectM.UI.RefinementstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.RefinementstationMenu>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryShareRefinement(entityManager, _Target) //(EntityManager entityManager, Entity target)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = this._RefinementstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _RefinementstationSubMenu.InputInventorySelectionGroup

		inputInventorySelectionGroup.ResetState()
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu2 = this._RefinementstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _RefinementstationSubMenu2.OutputInventorySelectionGroup

		outputInventorySelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass19_0()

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

		.ForEach<ProjectM.UI.RefinementstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	ProjectM.Network.NetworkId GetInputInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local7) //(Entity entity)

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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	ProjectM.Network.NetworkId GetOutputInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local7) //(Entity entity)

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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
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
                goto INSN_18278E9BC
            endif

		    if (local12 == 0)
                goto INSN_18278E9AA
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18278E9AA
            endif
		    return local2

		    INSN_18278E9AA:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18278E9BC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass24_0()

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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._RefinementStationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_0(Unity.Entities.Entity entity, ProjectM.UI.RefinementstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_1(Unity.Entities.Entity entity, ProjectM.UI.RefinementstationMenu refinementstationMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = refinementstationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = refinementstationMenu.InventorySubMenu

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
                goto INSN_182790276
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_182790276:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local55 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local55) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182790318
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__17_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_182790318:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = this._RefinementstationSubMenu
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_RefinementstationSubMenu, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_182790711
        endif
		UnityEngine.RectTransform subMenusParent2 = refinementstationMenu.SubMenusParent
		ProjectM.UI.RefinementstationSubMenu refinementstationSubMenu = refinementstationMenu.RefinementstationSubMenu

		ProjectM.UI.RefinementstationSubMenu refinementstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.RefinementstationSubMenu>(refinementstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._RefinementstationSubMenu = refinementstationSubMenu2
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu2 = this._RefinementstationSubMenu

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.InitializeTooltip()
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu3 = this._RefinementstationSubMenu
		UnityEngine.UI.Button toggleButton_Active = _RefinementstationSubMenu3.ToggleButton_Active
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = toggleButton_Active.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<OnStartRunning>b__17_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu4 = this._RefinementstationSubMenu
		UnityEngine.UI.Button toggleButton_Inactive = _RefinementstationSubMenu4.ToggleButton_Inactive
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick4 = toggleButton_Inactive.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<OnStartRunning>b__17_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu5 = this._RefinementstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _RefinementstationSubMenu5.InputInventorySelectionGroup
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
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu6 = this._RefinementstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _RefinementstationSubMenu6.OutputInventorySelectionGroup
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

		INSN_182790711:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._RefinementstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager11 = base.EntityManager
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu7 = this._RefinementstationSubMenu
		Unity.Entities.Entity _RefinementstationSubMenuEntity = this._RefinementstationSubMenuEntity

		this.AddComponentObject(_RefinementstationSubMenuEntity, _RefinementstationSubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.RefinementstationSubMenuMapper/RefinementstationTarget>()
		ulong local139 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local139) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _RefinementstationSubMenuEntity2 = this._RefinementstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _RefinementstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_5()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)
		        return boolean2
		    endif
            
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		    return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_2()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Refinementstation componentData = .GetComponentData<ProjectM.Refinementstation>()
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

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_6()

		UnityEngine.Debug.Log("Toggle Refinement!") //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleRefining(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_7()

		UnityEngine.Debug.Log("Toggle Refinement!") //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleRefining(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_8(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local18 = 0

		        Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		        System.Boolean boolean3 = ProjectM.EventHelper.TryMoveToInventory(entityManager3, local18, itemIndex, localPlayer, local21) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_9(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local8) //(Entity entity)
		    ulong local12 = 0

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local8) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.EventHelper.TrySplitItem(entityManager3, itemIndex, local12) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_10(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local18 = 0

		        Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		        System.Boolean boolean3 = ProjectM.EventHelper.TryMoveToInventory(entityManager3, local18, itemIndex, localPlayer, local21) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void <OnStartRunning>b__17_11(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = this.HasComponent<ProjectM.Refinementstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Refinementstation componentData = this.GetComponentData<ProjectM.Refinementstation>(local8) //(Entity entity)
		    ulong local12 = 0

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local8) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.EventHelper.TrySplitItem(entityManager3, itemIndex, local12) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


