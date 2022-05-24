Type: InventoryMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4

		if (local4 == 1)
		endif
        
		ProjectM.UI.MountSubMenu _MountSubMenu = this._MountSubMenu
		TMPro.TMP_InputField tagEditInputField = _MountSubMenu.TagEditInputField
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditInputField, local8) //(Object x, Object y)

		if (boolean == False)
            goto INSN_180CC0D01
        endif
		ProjectM.UI.MountSubMenu _MountSubMenu2 = this._MountSubMenu
		TMPro.TMP_InputField tagEditInputField2 = _MountSubMenu2.TagEditInputField

		if (tagEditInputField2.m_AllowInput == False)
            goto INSN_180CC0D01
        endif

		INSN_180CC0D01:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.MountSubMenu _MountSubMenu = this._MountSubMenu
		    TMPro.TMP_InputField tagEditInputField = _MountSubMenu.TagEditInputField
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(tagEditInputField, local9) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.UI.MountSubMenu _MountSubMenu2 = this._MountSubMenu
		        TMPro.TMP_InputField tagEditInputField2 = _MountSubMenu2.TagEditInputField

		        if (tagEditInputField2.m_AllowInput != False)
                    goto INSN_180CC171B
                endif
		    endif
            
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _GetItemDatasQuery = this._GetItemDatasQuery
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    ProjectM.InputFlag inputsDown = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		    System.Single single = inputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		    System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = inputState.
		      = inputState.

		    _InventorySubMenu2.HandleInput()
		    ProjectM.UI.MountSubMenu _MountSubMenu3 = this._MountSubMenu

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		    System.Single single3 = inputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		    System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = inputState.
		      = inputState.

		    _MountSubMenu3.HandleInput()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InventoryMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant25
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		this._GetItemDatasQuery = constant33

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.World world3 = base.World

		ProjectM.UI.UIDataSystem orCreateSystem2 = world3.GetOrCreateSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = orCreateSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem2 = world4.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem2
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 505

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.InventoryMenu>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu

		_InventorySubMenu.StartRunning()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		.DestroyEntity(_InventorySubMenuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity _MountSubMenuEntity = this._MountSubMenuEntity

		.DestroyEntity(_MountSubMenuEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.InventoryMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass19_0()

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

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity GetMountFeedInventory()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity mount = this.GetMount()

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.FeedableInventory>(entityManager, mount, local1) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean == False)
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		    return boolean
		endif
        

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity GetMount()
		ulong local2 = 0
		System.Int32 108 = 108
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		System.Single single = _UIDataSystem.LocalUser.CharacterPosition.z
		enumeratorInstance.localUserCharacterPosition.z = single
		ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		ProjectM.Team userTeam = _UIDataSystem2.LocalUser.UserTeam
		enumeratorInstance.userTeam = userTeam
		  = _UIDataSystem2.
		enumeratorInstance. = _UIDataSystem2
		enumeratorInstance.nearestDist = 3.4028235E+38
		ulong local15 = 0
		enumeratorInstance.horse = local15
		System.Int32 20 = 20
		System.Int32 3 = 3

		..ctor(20, 3) //(Int32 initialCapacity, Allocator allocator)

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		enumeratorInstance.teamChecker = constant26
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		enumeratorInstance.teamChecker._TeamsChecked = _TeamsChecked

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Mounter>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellTarget>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.InventoryOwner>(local4) //(Entity entity)

		        if (boolean3 != False)
		            enumeratorInstance.horse = local4
		        endif
                
		        Unity.Entities.Entity horse = enumeratorInstance.horse
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean == False)
                    goto INSN_180CC1498
                endif

		        Unity.Entities.EntityQueryBuilder entities = .Entities
		          = entities.
		          = entities.
		          = entities.
		          = entities.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithAll<ProjectM.Mountable>()
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		        System.Int32 112 = 112

		        ..ctor(enumeratorInstance, {'<GetMount>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        .ForEach<Unity.Transforms.Translation, ProjectM.Team>()

		        INSN_180CC1498:
		        Unity.Entities.Entity horse2 = enumeratorInstance.horse

		        .Dispose()

		        if (constant56 != 0)
                    goto INSN_180CC14E9
                endif
		        return horse2
		        throw new System.NullReferenceException()

		        INSN_180CC14E9:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity GetMountInventory()

		if (constant1 == 0)
		endif
        

		Unity.Entities.Entity mount = this.GetMount()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.InventoryOwner>(mount) //(Entity entity)

		if (boolean != False)
            goto INSN_180CC1088
        endif
		ulong local7 = 0

		[instruction error - managed method being called is null]
		return boolean

		INSN_180CC1088:
		return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity GetLocalPlayer()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity characterEntity = _UIDataSystem.LocalUser.CharacterEntity
		return characterEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void <OnStartRunning>b__16_0(Unity.Entities.Entity entity, ProjectM.UI.InventoryMenu inventoryMenu)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = inventoryMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = inventoryMenu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu
		    ulong local18 = 0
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
		    ulong local21 = 0

		    ..ctor()
		    System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		    func..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'GetMountInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ..ctor()
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__16_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    _InventorySubMenu2._Settings = 1

		    System.Int32 value = .Value
		    _InventorySubMenu2._Settings.StartTab = value

		    ProjectM.InputFlag value2 = .Value
		    _InventorySubMenu2._Settings.UseItemFlag = value2

		    ProjectM.InputFlag value3 = .Value
		    _InventorySubMenu2._Settings.TransferItemFlag = value3

		    ProjectM.InputFlag value4 = .Value
		    _InventorySubMenu2._Settings.SplitItemFlag = value4

		    ProjectM.InputFlag value5 = .Value
		    _InventorySubMenu2._Settings.RepairItemFlag = value5

		    ProjectM.InputFlag value6 = .Value
		    _InventorySubMenu2._Settings.DropItemFlag = value6

		    ProjectM.InputFlag value7 = .Value
		    _InventorySubMenu2._Settings.UnEquipItemFlag = value7

		    ProjectM.InputFlag value8 = .Value
		    _InventorySubMenu2._Settings.StartCraftFlag = value8

		    ProjectM.InputFlag value9 = .Value
		    _InventorySubMenu2._Settings.CancelCraftFlag = value9

		    if ( != 0)

		        System.Boolean value10 = .Value
		        _InventorySubMenu2._Settings.InitStandardDrag = value10
		    endif
            

		    if (func3 == 0)
                goto INSN_180CC2428
            endif
		    _InventorySubMenu2._Settings.GetLocalUserEntity = func3

		    INSN_180CC2428:

		    if (func == 0)
                goto INSN_180CC243F
            endif
		    _InventorySubMenu2._Settings.GetLocalInventoryEntity = func

		    INSN_180CC243F:

		    if (func2 == 0)
                goto INSN_180CC245B
            endif
		    _InventorySubMenu2._Settings.GetRemoteInventoryEntity = func2

		    INSN_180CC245B:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = this._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu3.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local39 = 0

		    fakeTooltip.InitializeTooltip(entityManager, orCreateSystem, orCreateSystem2, local39) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = this._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu4.AbilityTooltip

		    if (abilityTooltip == 0)
                goto INSN_180CC24E3
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    abilityTooltip.InitializeTooltip(entityManager2, orCreateSystem, orCreateSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = this._InventorySubMenu

		    INSN_180CC24E3:
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu5.SelfSortButton
		    ulong local48 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(selfSortButton, local48) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_180CC2586
            endif
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu6.SelfSortButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = selfSortButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_180CC2586:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = this._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu7.SmartMergeButton
		    ulong local59 = 0

		    smartMergeButton.interactable = local59
		endif
        
		ProjectM.UI.EmptySubMenu _EmptySubMenu = this._EmptySubMenu
		ulong local62 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_EmptySubMenu, local62) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_180CC2628
        endif
		UnityEngine.RectTransform subMenusParent2 = inventoryMenu.SubMenusParent
		ProjectM.UI.EmptySubMenu emptySubMenu = inventoryMenu.EmptySubMenu

		ProjectM.UI.EmptySubMenu emptySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.EmptySubMenu>(emptySubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._EmptySubMenu = emptySubMenu2

		INSN_180CC2628:
		ProjectM.UI.MountSubMenu _MountSubMenu = this._MountSubMenu
		ulong local69 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_MountSubMenu, local69) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180CC27ED
        endif
		UnityEngine.RectTransform subMenusParent3 = inventoryMenu.SubMenusParent
		ProjectM.UI.MountSubMenu mountSubMenu = inventoryMenu.MountSubMenu

		ProjectM.UI.MountSubMenu mountSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.MountSubMenu>(mountSubMenu, subMenusParent3) //(T prefab, RectTransform anchor)
		this._MountSubMenu = mountSubMenu2
		ProjectM.UI.MountSubMenu _MountSubMenu2 = this._MountSubMenu
		ulong local75 = 0

		..ctor()

		..ctor()
		System.Func`1<Unity.Entities.Entity> func4 = new System.Func`1<Unity.Entities.Entity>()

		func4..ctor(this, {'GetMountInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<Unity.Entities.Entity> func5 = new System.Func`1<Unity.Entities.Entity>()

		func5..ctor(this, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<Unity.Entities.Entity> func6 = new System.Func`1<Unity.Entities.Entity>()

		func6..ctor(this, {'GetMountFeedInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_MountSubMenu2.InitSettings()
		ProjectM.UI.MountSubMenu _MountSubMenu3 = this._MountSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _MountSubMenu3.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ulong local85 = 0

		fakeTooltip2.InitializeTooltip(entityManager3, orCreateSystem, orCreateSystem2, local85) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)

		INSN_180CC27ED:

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.InventorySubMenu _InventorySubMenu8 = this._InventorySubMenu

		Unity.Entities.Entity entity = ProjectM.UI.HUDMenuHelper.CreateSubMenuEntity(entityManager4, entity, _InventorySubMenu8) //(EntityManager entityManager, Entity parentMenuEntity, HUDMenu subMenu)
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.MountSubMenu _MountSubMenu4 = this._MountSubMenu

		Unity.Entities.Entity entity2 = ProjectM.UI.HUDMenuHelper.CreateSubMenuEntity(entityManager5, entity, _MountSubMenu4) //(EntityManager entityManager, Entity parentMenuEntity, HUDMenu subMenu)
		this._MountSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		Unity.Entities.Entity _MountSubMenuEntity = this._MountSubMenuEntity

		System.Boolean boolean5 = this.AddComponent<ProjectM.UI.MountSubMenuMapper/MountMenuTarget>(_MountSubMenuEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__16_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void <OnStartRunning>b__16_1()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity characterEntity = _UIDataSystem.LocalUser.CharacterEntity

		ProjectM.EventHelper.SortAllItems(entityManager, characterEntity) //(EntityManager entityManager, Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void <OnUpdate>b__18_0(Unity.Entities.Entity entity, ProjectM.UI.InventoryMenu menu)
		ulong local3 = 0
		System.Int32 108 = 108
		ulong local5 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity characterEntity = _UIDataSystem.LocalUser.CharacterEntity
		ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass19_0 enumeratorInstance = new ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass19_0()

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

		_InventorySubMenu.OnUpdateFromParent(entityManager, characterEntity, returnEntity, orCreateSystem, orCreateSystem2, localizationKeys) //(EntityManager entityManager, Entity localPlayerEntity, Entity localUserEntity, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, InventoryLocalizationKeys localizationKeys)

		Unity.Entities.Entity mount = this.GetMount()
		ulong local53 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (mount != 0)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _MountSubMenuEntity = this._MountSubMenuEntity

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.UI.MountSubMenuMapper/MountMenuTarget>(entityManager2, _MountSubMenuEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean != False)

		        if (constant41 == 0)
		        endif
                

		        Unity.Entities.Entity mount2 = this.GetMount()

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.InventoryOwner>(mount2) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_180CC2D5E
                endif
		        ulong local65 = 0

		        [instruction error - managed method being called is null]

		        INSN_180CC2D5E:

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Mounter>()

		        if (boolean3 == False)
                    goto INSN_180CC2DE0
                endif
		        ulong local69 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellTarget>(entityManager5, local69, local5) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean4 == False)
                    goto INSN_180CC2DE0
                endif

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        System.Boolean boolean5 = this.HasComponent<ProjectM.InventoryOwner>(local5) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_180CC2DE0
                endif

		        INSN_180CC2DE0:
		        ulong local75 = 0
		        ProjectM.UI.MountSubMenu _MountSubMenu = this._MountSubMenu

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys

		        _MountSubMenu.OnUpdateFromParent(entityManager7, characterEntity, returnEntity, orCreateSystem, orCreateSystem2, localizationKeys2) //(EntityManager entityManager, Entity localPlayerEntity, Entity localUserEntity, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, InventoryLocalizationKeys localizationKeys)

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        this.SetComponentData<ProjectM.UI.MountSubMenuMapper/MountMenuTarget>()
		    endif
            
		    ProjectM.UI.MountSubMenu _MountSubMenu2 = this._MountSubMenu

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.MountSubMenu>()
		    ProjectM.UI.EmptySubMenu _EmptySubMenu = this._EmptySubMenu
		    System.Boolean local86 = mount == 0

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.EmptySubMenu>(_EmptySubMenu, local86) //(T behaviour, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


