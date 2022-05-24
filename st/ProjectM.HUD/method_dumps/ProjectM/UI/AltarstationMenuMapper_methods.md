Type: AltarstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.AltarstationSubMenu local5 = this._AltarstationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.AltarstationSubMenu local9 = this._AltarstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> local10 = local9.RequirementsGridSelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> local11 = local9.AbilitiesSelectionGroup

		        if (local11 != 0)

		            if ( < 0)
		            endif
                    
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local12 = local9.ItemGridSelectionGroup

		            if (local12 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu = this._AltarstationSubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AltarstationSubMenu, local4) //(Object x, Object y)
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
            goto INSN_180D83855
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_180D83855:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AltarstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local9[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant31
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local15[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local15[1] = componentType3

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant40
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local25[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local25[1] = componentType5

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._GetItemDatasQuery = constant49

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu = this._AltarstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_AltarstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180D83C89
        endif
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu2 = this._AltarstationSubMenu

		UnityEngine.GameObject gameObject2 = _AltarstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_180D83C89:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 511

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.AltarstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.AltarstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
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

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__19_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.AltarstationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.AltarstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.AltarstationMenuMapper/<>c__DisplayClass21_0()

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

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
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
                goto INSN_180D8348C
            endif

		    if (local12 == 0)
                goto INSN_180D8347A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_180D8347A
            endif
		    return local2

		    INSN_180D8347A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_180D8348C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._AltarstationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnStartRunning>b__17_0(Unity.Entities.Entity entity, ProjectM.UI.AltarstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnStartRunning>b__17_1(Unity.Entities.Entity entity, ProjectM.UI.AltarstationMenu altarstationMenu)
		ulong local3 = 0
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local5 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local7) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = altarstationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = altarstationMenu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local13 = 0

		    ..ctor(local13) //(T value)

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__17_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__17_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local21 = 0
		    ulong local22 = 0

		    _InventorySubMenu2.InitSettings()
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    fakeTooltip.InitializeTooltip(entityManager, _GameDataSystem, _PrefabCollectionSystem, local22) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip != 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		        abilityTooltip.InitializeTooltip(entityManager2, _GameDataSystem2, _PrefabCollectionSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu4.SmartMergeButton
		    ulong local38 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(smartMergeButton, local38) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_180D8462B
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_180D8462B:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local49 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local49) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_180D846CD
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__17_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_180D846CD:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu = this._AltarstationSubMenu
		ulong local63 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_AltarstationSubMenu, local63) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180D8490D
        endif
		UnityEngine.RectTransform subMenusParent2 = altarstationMenu.SubMenusParent
		ProjectM.UI.AltarstationSubMenu altarstationSubMenu = altarstationMenu.AltarstationSubMenu

		ProjectM.UI.AltarstationSubMenu altarstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.AltarstationSubMenu>(altarstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._AltarstationSubMenu = altarstationSubMenu2
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu2 = this._AltarstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _AltarstationSubMenu2.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		fakeTooltip2.InitializeTooltip()
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu3 = this._AltarstationSubMenu
		ProjectM.UI.AbilityTooltip abilityTooltip2 = _AltarstationSubMenu3.AbilityTooltip

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem
		ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		abilityTooltip2.InitializeTooltip(entityManager4, _GameDataSystem3, _PrefabCollectionSystem3) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu4 = this._AltarstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemGridSelectionGroup = _AltarstationSubMenu4.ItemGridSelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__17_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu5 = this._AltarstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local90 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu6 = this._AltarstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local96 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()

		INSN_180D8490D:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager8 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._AltarstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager10 = base.EntityManager
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu7 = this._AltarstationSubMenu
		Unity.Entities.Entity _AltarstationSubMenuEntity = this._AltarstationSubMenuEntity

		this.AddComponentObject(_AltarstationSubMenuEntity, _AltarstationSubMenu7) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.AltarstationSubMenuMapper/WorkstationTarget>()
		ulong local120 = 0

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local120) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _AltarstationSubMenuEntity2 = this._AltarstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _AltarstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__17_5()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnStartRunning>b__17_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnStartRunning>b__17_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnStartRunning>b__17_6(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.TryTakeItem(entityManager, itemIndex, _Target, localPlayer) //(EntityManager entityManager, Int32 index, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void <OnUpdate>b__19_0(Unity.Entities.Entity entity, ProjectM.UI.AltarstationMenu menu)
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.AltarstationMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.AltarstationMenuMapper/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		ulong local17 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = local17.Entities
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
		System.Collections.Generic.List`1<InputContextEntry/Data> _AltarstationContextEntriesCache = this._AltarstationContextEntriesCache

		_AltarstationContextEntriesCache.Clear()
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu = this._AltarstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemGridSelectionGroup = _AltarstationSubMenu.ItemGridSelectionGroup

		System.Boolean boolean = itemGridSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		    System.Int64 local59 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		endif
        
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu2 = this._AltarstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = _AltarstationSubMenu2.BonusesSelectionGroup

		System.Boolean boolean2 = bonusesSelectionGroup.TryGetHoveredEntry()

		if (boolean2 == False)
            goto INSN_180D85312
        endif
		System.Int64 local63 = 1
		  = boolean2.
		StunLocalization.LocalizedKeyValue[] local64 = new StunLocalization.LocalizedKeyValue[1]

		if ( == local4)
            goto INSN_180D850DA
        endif
		local63 += 224

		T value = .Value

		System.String string = StunLocalization.Localization.Get()

		INSN_180D850DA:

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		ulong local71 = 0
		local64[0] = constant58
		local64[0] = local72
		local64[0] = local73
		local64[0] = local74

		System.Boolean boolean3 = .Set(local71, local64) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu3 = this._AltarstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip = _AltarstationSubMenu3.FakeTooltip

		UnityEngine.RectTransform rect = .Rect

		UnityEngine.Vector3 position = .position
		  = rect.
		System.Single single = position.z

		System.Boolean boolean4 = fakeTooltip.SetTooltip()

		INSN_180D85312:
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu4 = this._AltarstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> abilitiesSelectionGroup = _AltarstationSubMenu4.AbilitiesSelectionGroup

		System.Boolean boolean5 = abilitiesSelectionGroup.TryGetHoveredEntry()

		if (boolean5 == False)
            goto INSN_180D853ED
        endif
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu5 = this._AltarstationSubMenu
		ProjectM.UI.AbilityTooltip abilityTooltip = _AltarstationSubMenu5.AbilityTooltip

		UnityEngine.RectTransform rect2 = abilitiesSelectionGroup.Rect

		UnityEngine.Vector3 position2 = abilitiesSelectionGroup.position
		ulong local98 = 0
		  = rect2.
		System.Single single2 = position2.z

		System.Boolean boolean6 = abilityTooltip.SetTooltip()

		INSN_180D853ED:

		if (boolean4 != False)
            goto INSN_180D85413
        endif
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu6 = this._AltarstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _AltarstationSubMenu6.FakeTooltip

		fakeTooltip2.DisableTooltip()

		INSN_180D85413:

		if (boolean6 != False)
            goto INSN_180D85445
        endif
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu7 = this._AltarstationSubMenu
		ProjectM.UI.AbilityTooltip abilityTooltip2 = _AltarstationSubMenu7.AbilityTooltip

		UnityEngine.GameObject gameObject = abilityTooltip2.gameObject
		ulong local110 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local110) //(GameObject gameObject, Boolean isActive)

		INSN_180D85445:
		ProjectM.UI.AltarstationSubMenu _AltarstationSubMenu8 = this._AltarstationSubMenu
		ProjectM.UI.InputContextsCollection controllerInputContexts = _AltarstationSubMenu8.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		System.Collections.Generic.List`1<InputContextEntry/Data> _AltarstationContextEntriesCache2 = this._AltarstationContextEntriesCache

		entryGroup.RefreshEntries(_AltarstationContextEntriesCache2) //(List`1 entryData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


