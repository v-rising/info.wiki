Type: PylonstationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.PylonstationSubMenu local5 = this._PylonstationSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.PylonstationSubMenu local9 = this._PylonstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local10 = local9.InputInventorySelectionGroup

		    if (local10 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu = this._PylonstationSubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_PylonstationSubMenu, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu2 = this._PylonstationSubMenu
		endif
        
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		if (_InventorySubMenu == 0)
            goto INSN_18278ACFE
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		ulong local12 = 0
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		_InventorySubMenu.HandleInput()

		INSN_18278ACFE:
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext == False)
            goto INSN_18278AD25
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_18278AD25:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PylonstationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu = this._PylonstationSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_PylonstationSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18278B0E9
        endif
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu2 = this._PylonstationSubMenu

		UnityEngine.GameObject gameObject2 = _PylonstationSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_18278B0E9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void OnStartRunning()
		ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0 enumeratorInstance = new ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local8 = 502

		_InputSystem.AddInputContext(this, world, local8) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnStartRunning>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PylonstationMenu/InitData>()

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		System.Int32 112 = 112
		  = entities2.
		  = entities2.
		  = entities2.
		  = entities2.

		..ctor(enumeratorInstance, {'<OnStartRunning>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PylonstationMenu>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = _InventorySubMenu.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu = this._PylonstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _PylonstationSubMenu.InputInventorySelectionGroup

		inputInventorySelectionGroup.ResetState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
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

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.PylonstationMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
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
                goto INSN_18278A93C
            endif

		    if (local12 == 0)
                goto INSN_18278A92A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18278A92A
            endif
		    return local2

		    INSN_18278A92A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18278A93C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass20_0()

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

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._StationContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void <OnUpdate>b__17_0(Unity.Entities.Entity entity, ProjectM.UI.PylonstationMenu menu)
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		System.Collections.Generic.List`1<InputContextEntry/Data> _StationContextEntriesCache = this._StationContextEntriesCache

		_StationContextEntriesCache.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()
		ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass20_0()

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
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu = this._PylonstationSubMenu
		ulong local51 = 0
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _PylonstationSubMenu.InputInventorySelectionGroup

		System.Boolean boolean = inputInventorySelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = inputInventorySelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        ulong local58 = 0
		        System.Int32 2 = 2
		        StunLocalization.LocalizationKey pickUpKey = localizationKeys2.PickUpKey

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        System.Int64 local62 = 0x80000000
		        StunLocalization.LocalizationKey takeKey = localizationKeys3.TakeKey

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            System.Int64 local66 = 0x10000000
		            StunLocalization.LocalizationKey splitKey = localizationKeys4.SplitKey

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu2 = this._PylonstationSubMenu
		        UnityEngine.Transform tooltipAnchor = _PylonstationSubMenu2.TooltipAnchor
		        ProjectM.UI.FakeTooltip fakeTooltip = _PylonstationSubMenu2.FakeTooltip

		        UnityEngine.Vector3 position = .position
		          = position.

		        ..ctor(localPlayer) //(T value)
		          = localPlayer.

		        ..ctor(localPlayer) //(T value)
		        ulong local76 = 0
		        ulong local77 = 0
		        ulong local78 = 0

		        System.Boolean boolean3 = fakeTooltip.SetTooltip(local78, local58, local78, local76, local4, local4, local76, local79, local76, local76, local77, local76) //(Vector3 position, PrefabGUID entry, Nullable`1 localPlayer, Nullable`1 entity, String subText, List`1 requirements, Nullable`1 repairRecipeData, Boolean showAmount, Nullable`1 container, Nullable`1 localUser, Boolean showSalvageListHeader, Nullable`1 bloodPotionInfo)
		    endif
            
		    ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu3 = this._PylonstationSubMenu
		    UnityEngine.RectTransform tooltipAnchor_Recipes = _PylonstationSubMenu3.TooltipAnchor_Recipes

		    UnityEngine.Vector3 position2 = .position

		    if (local51 != 0)
                goto INSN_18278BD70
            endif
		    ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu4 = this._PylonstationSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _PylonstationSubMenu4.FakeTooltip

		    fakeTooltip2.DisableTooltip()

		    INSN_18278BD70:
		    ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu5 = this._PylonstationSubMenu
		    ProjectM.UI.InputContextsCollection controllerInputContexts = _PylonstationSubMenu5.ControllerInputContexts
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		    System.Collections.Generic.List`1<InputContextEntry/Data> _StationContextEntriesCache2 = this._StationContextEntriesCache

		    entryGroup.RefreshEntries(_StationContextEntriesCache2) //(List`1 entryData)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


