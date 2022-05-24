Type: ServantCoffinstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		keyFlags.value__ = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		this._InputState = constant1
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		this._InputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		this._InputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		this._InputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		this._InputState.MouseWorldPosition.z = single
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = inputState.
		this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single2
		  = inputState.
		this. = mouseWorldPositionPlayerPlane
		this. = single2

		if (_InventorySubMenu != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ulong local12 = 0
		    ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		    System.Single single3 = inputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		    System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = inputState.
		      = inputState.

		    _InventorySubMenu.HandleInput()
		endif
        
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_1830B151F
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_1830B151F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServantCoffinstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant23
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant32
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local19[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local19[1] = componentType5

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._GetItemDatasQuery = constant41

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ServantCoffinstationSubMenu _ServantCoffinstationSubMenu = this._ServantCoffinstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ServantCoffinstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1830B18D9
        endif
		ProjectM.UI.ServantCoffinstationSubMenu _ServantCoffinstationSubMenu2 = this._ServantCoffinstationSubMenu

		UnityEngine.GameObject gameObject2 = _ServantCoffinstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_1830B18D9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 513

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ServantCoffinstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__15_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ServantCoffinstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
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

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.ServantCoffinstationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	ProjectM.Network.NetworkId GetLocalPlayerInventory()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(localPlayer) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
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
                goto INSN_1830B113C
            endif

		    if (local12 == 0)
                goto INSN_1830B112A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_1830B112A
            endif
		    return local2

		    INSN_1830B112A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_1830B113C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.ServantCoffinstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.ServantCoffinstationMenuMapper/<>c__DisplayClass21_0()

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

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = 

		[instruction error - managed method being called is null]
		this._InteractBuff = 

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void <OnStartRunning>b__15_0(Unity.Entities.Entity entity, ProjectM.UI.ServantCoffinstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void <OnStartRunning>b__15_1(Unity.Entities.Entity entity, ProjectM.UI.ServantCoffinstationMenu servantStation)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = servantStation.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = servantStation.InventorySubMenu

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

		    func..ctor(this, {'<OnStartRunning>b__15_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__15_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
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
		        ulong local40 = 0

		        abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu4.SelfSortButton
		    ulong local44 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(selfSortButton, local44) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1830B2302
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu5.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__15_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_1830B2302:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu6.SmartMergeButton
		    ulong local55 = 0

		    smartMergeButton.interactable = local55
		endif
        
		ProjectM.UI.ServantCoffinstationSubMenu _ServantCoffinstationSubMenu = this._ServantCoffinstationSubMenu
		ulong local58 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_ServantCoffinstationSubMenu, local58) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1830B238C
        endif
		UnityEngine.RectTransform subMenusParent2 = servantStation.SubMenusParent
		ProjectM.UI.ServantCoffinstationSubMenu servantCoffinstationSubMenu = servantStation.ServantCoffinstationSubMenu

		ProjectM.UI.ServantCoffinstationSubMenu servantCoffinstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ServantCoffinstationSubMenu>(servantCoffinstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._ServantCoffinstationSubMenu = servantCoffinstationSubMenu2

		INSN_1830B238C:

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._ServantCoffinstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean4 = this.AddComponentData<ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget>()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.ServantCoffinstationSubMenu _ServantCoffinstationSubMenu2 = this._ServantCoffinstationSubMenu
		Unity.Entities.Entity _ServantCoffinstationSubMenuEntity = this._ServantCoffinstationSubMenuEntity

		this.AddComponentObject(_ServantCoffinstationSubMenuEntity, _ServantCoffinstationSubMenu2) //(Entity entity, Object componentData)
		ulong local86 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local86) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _ServantCoffinstationSubMenuEntity2 = this._ServantCoffinstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _ServantCoffinstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__15_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__15_4()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void <OnStartRunning>b__15_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void <OnUpdate>b__17_0(Unity.Entities.Entity entity, ProjectM.UI.ServantCoffinstationMenu menu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.ServantCoffinstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.ServantCoffinstationMenuMapper/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		ulong local15 = 0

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
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


