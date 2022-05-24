Type: WorkstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant5
		ProjectM.UI.WorkstationSubMenu local5 = this._WorkstationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.WorkstationSubMenu local9 = this._WorkstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> local10 = local9.RecipesGridSelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = local9.ItemOutputGridSelectionGroup

		        if (local11 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0
		ProjectM.UI.WorkstationSubMenu local3 = this._WorkstationSubMenu
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean local6 = UnityEngine.Object.op_Inequality(local3, local5) //(Object x, Object y)

		if (local6 != False)
		    ProjectM.UI.WorkstationSubMenu local7 = this._WorkstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> local8 = local7.RecipesGridSelectionGroup

		    if ( != local2)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WorkstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant23
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		this._GetItemDatasQuery = constant32
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local19[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local19[1] = componentType5

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant41

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = this._WorkstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_WorkstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181A64989
        endif
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu2 = this._WorkstationSubMenu

		UnityEngine.GameObject gameObject2 = _WorkstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_181A64989:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 502

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.WorkstationMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.WorkstationMenu>()
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _WorkstationSubMenu.RecipesGridSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup = _WorkstationSubMenu.ItemOutputGridSelectionGroup
		itemOutputGridSelectionGroup._EntryGroup = recipesGridSelectionGroup
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu2 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup2 = _WorkstationSubMenu2.RecipesGridSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup2 = _WorkstationSubMenu2.ItemOutputGridSelectionGroup
		recipesGridSelectionGroup2.<CanSelectEntries>k__BackingField = itemOutputGridSelectionGroup2
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu3 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup3 = _WorkstationSubMenu3.ItemOutputGridSelectionGroup

		itemOutputGridSelectionGroup3.ResetState()
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu4 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup3 = _WorkstationSubMenu4.RecipesGridSelectionGroup

		recipesGridSelectionGroup3.ResetState()
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu5 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup4 = _WorkstationSubMenu5.RecipesGridSelectionGroup
		ulong local47 = 0
		System.Int64 local48 = 1

		recipesGridSelectionGroup4.SetFocused(local48, local47) //(Boolean focus, Direction direction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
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

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0 enumeratorInstance = new ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		enumeratorInstance.entityManager = entityManager

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.WorkstationMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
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

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass20_0()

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

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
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
                goto INSN_181A63CDC
            endif

		    if (local12 == 0)
                goto INSN_181A63CCA
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_181A63CCA
            endif
		    return local2

		    INSN_181A63CCA:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_181A63CDC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._WorkstationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.WorkstationMenu/InitData& initData)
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

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_1(Unity.Entities.Entity entity, ProjectM.UI.WorkstationMenu workstationMenu)
		this._WorkstationMenu = workstationMenu

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = workstationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = workstationMenu.InventorySubMenu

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
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'<OnStartRunning>b__16_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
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

		        abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu4.SmartMergeButton
		    ulong local43 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(smartMergeButton, local43) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181A6562A
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_181A6562A:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local54 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local54) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_181A656CC
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__16_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_181A656CC:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = this._WorkstationSubMenu
		ulong local67 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_WorkstationSubMenu, local67) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_181A659C6
        endif
		UnityEngine.RectTransform subMenusParent2 = workstationMenu.SubMenusParent
		ProjectM.UI.WorkstationSubMenu workstationSubMenu = workstationMenu.WorkstationSubMenu

		ProjectM.UI.WorkstationSubMenu workstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.WorkstationSubMenu>(workstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._WorkstationSubMenu = workstationSubMenu2
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu2 = this._WorkstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _WorkstationSubMenu2.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		fakeTooltip2.InitializeTooltip()
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu3 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _WorkstationSubMenu3.RecipesGridSelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__16_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu4 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup2 = _WorkstationSubMenu4.RecipesGridSelectionGroup
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(this, {'<OnStartRunning>b__16_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action2. = action2
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu5 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup = _WorkstationSubMenu5.ItemOutputGridSelectionGroup
		System.Action`1<System.Int32> action3 = new System.Action`1<System.Int32>()

		action3..ctor(this, {'<OnStartRunning>b__16_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action3. = action3
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu6 = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup2 = _WorkstationSubMenu6.ItemOutputGridSelectionGroup
		System.Action`1<System.Int32> action4 = new System.Action`1<System.Int32>()

		action4..ctor(this, {'<OnStartRunning>b__16_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action4. = action4

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu7 = this._WorkstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local96 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu8 = this._WorkstationSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local102 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()

		INSN_181A659C6:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = this._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._WorkstationSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu9 = this._WorkstationSubMenu
		Unity.Entities.Entity _WorkstationSubMenuEntity = this._WorkstationSubMenuEntity

		this.AddComponentObject(_WorkstationSubMenuEntity, _WorkstationSubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean5 = this.AddComponentData<ProjectM.UI.WorkstationSubMenuMapper/WorkstationTarget>()
		ulong local126 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local126) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _WorkstationSubMenuEntity2 = this._WorkstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _WorkstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_4()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_5()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_6(System.Int32 itemIndex)
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _WorkstationSubMenu.RecipesGridSelectionGroup

		System.Boolean boolean = recipesGridSelectionGroup.TryGetEntry()

		if (boolean != False)
		    ulong local6 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		      = local3.
		    Unity.Entities.Entity _Target = this._Target

		    ProjectM.EventHelper.TryCraftItem(entityManager, local6, _Target, 1) //(EntityManager entityManager, PrefabGUID recipeId, Entity target, Int32 amount)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_7(System.Int32 itemIndex)
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = this._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _WorkstationSubMenu.RecipesGridSelectionGroup

		System.Boolean boolean = recipesGridSelectionGroup.TryGetEntry()

		if (boolean != False)
		    ulong local6 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		      = local3.
		    Unity.Entities.Entity _Target = this._Target

		    ProjectM.EventHelper.TryStopCraftItem(entityManager, local6, _Target) //(EntityManager entityManager, PrefabGUID recipeId, Entity target)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_8(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		ProjectM.EventHelper.TryTakeItem(entityManager, itemIndex, _Target, localPlayer) //(EntityManager entityManager, Int32 index, Entity fromEntity, Entity toEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void <OnStartRunning>b__16_9(System.Int32 itemIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TrySplitItem(entityManager, itemIndex, _Target) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


