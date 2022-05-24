Type: <>c__DisplayClass15_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__0(Unity.Entities.Entity entity, ProjectM.UI.PylonstationMenu/InitData& initData)
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this
		<>4__this._Target = constant2
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		<>4__this2._InteractBuff = interactBuff
		ProjectM.UI.PylonstationMenuMapper <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this4 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this4._Target

		ProjectM.Audio.StationSounds.PlayOpenSound(entityManager, _Target) //(EntityManager entityManager, Entity entity)
		ProjectM.UI.PylonstationMenuMapper <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager2 = <>4__this5.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__1(Unity.Entities.Entity entity, ProjectM.UI.PylonstationMenu workstationMenu)
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this
		ulong local5 = 0

		Unity.Entities.World world = <>4__this.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		ProjectM.UI.InventorySubMenu _InventorySubMenu = <>4__this2._InventorySubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_InventorySubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.PylonstationMenuMapper <>4__this3 = this.<>4__this
		    UnityEngine.RectTransform subMenusParent = workstationMenu.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = workstationMenu.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    <>4__this3._InventorySubMenu = inventorySubMenu2
		    ProjectM.UI.PylonstationMenuMapper <>4__this4 = this.<>4__this
		    ulong local20 = 0

		    ..ctor(local20) //(T value)

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()

		    ..ctor()
		    System.Int32 2 = 2

		    ..ctor()

		    ..ctor()
		    System.Func`1<Unity.Entities.Entity> <>9__4 = this.<>9__4

		    if (<>9__4 == 0)
		        System.Func`1<Unity.Entities.Entity> func = new System.Func`1<Unity.Entities.Entity>()

		        func..ctor(this, {'<OnStartRunning>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        this.<>9__4 = func
		    endif
            
		    ProjectM.UI.PylonstationMenuMapper <>4__this5 = this.<>4__this
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(<>4__this5, {'GetLocalPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> <>9__5 = this.<>9__5

		    if (<>9__5 != 0)
                goto INSN_182824D8B
            endif
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    this.<>9__5 = func3

		    INSN_182824D8B:
		    ulong local33 = 0

		    .InitSettings()
		    ProjectM.UI.PylonstationMenuMapper <>4__this6 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = <>4__this6._InventorySubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _InventorySubMenu2.FakeTooltip

		    Unity.Entities.EntityManager entityManager = <>4__this6.EntityManager
		    ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		    fakeTooltip.InitializeTooltip(entityManager, gameDataSystem, orCreateSystem, local33) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    ProjectM.UI.PylonstationMenuMapper <>4__this7 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu3 = <>4__this7._InventorySubMenu
		    ProjectM.UI.AbilityTooltip abilityTooltip = _InventorySubMenu3.AbilityTooltip

		    if (abilityTooltip == 0)
                goto INSN_182824EF0
            endif

		    Unity.Entities.EntityManager entityManager2 = <>4__this7.EntityManager
		    ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		    abilityTooltip.InitializeTooltip(entityManager2, gameDataSystem2, orCreateSystem) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    ProjectM.UI.PylonstationMenuMapper <>4__this8 = this.<>4__this

		    INSN_182824EF0:
		    ProjectM.UI.InventorySubMenu _InventorySubMenu4 = <>4__this8._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton = _InventorySubMenu4.SmartMergeButton
		    ulong local50 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(smartMergeButton, local50) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182824FC5
            endif
		    ProjectM.UI.PylonstationMenuMapper <>4__this9 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu5 = <>4__this9._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton2 = _InventorySubMenu5.SmartMergeButton
		    UnityEngine.Events.UnityAction <>9__2 = this.<>9__2
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = smartMergeButton2.m_OnClick

		    if (<>9__2 != 0)
                goto INSN_182824FAE
            endif
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    this.<>9__2 = unityAction

		    INSN_182824FAE:

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_182824FC5:
		    ProjectM.UI.PylonstationMenuMapper <>4__this10 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu6 = <>4__this10._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton = _InventorySubMenu6.SelfSortButton
		    ulong local64 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(selfSortButton, local64) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18282509E
            endif
		    ProjectM.UI.PylonstationMenuMapper <>4__this11 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu7 = <>4__this11._InventorySubMenu
		    ProjectM.UI.SimpleStunButton selfSortButton2 = _InventorySubMenu7.SelfSortButton
		    UnityEngine.Events.UnityAction <>9__3 = this.<>9__3
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selfSortButton2.m_OnClick

		    if (<>9__3 != 0)
                goto INSN_182825087
            endif
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    this.<>9__3 = unityAction2

		    INSN_182825087:

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		    INSN_18282509E:
		    ProjectM.UI.PylonstationMenuMapper <>4__this12 = this.<>4__this
		    ProjectM.UI.InventorySubMenu _InventorySubMenu8 = <>4__this12._InventorySubMenu
		    ProjectM.UI.SimpleStunButton smartMergeButton3 = _InventorySubMenu8.SmartMergeButton

		    smartMergeButton3.interactable = True
		endif
        
		ProjectM.UI.PylonstationMenuMapper <>4__this13 = this.<>4__this
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu = <>4__this13._PylonstationSubMenu
		ulong local82 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(_PylonstationSubMenu, local82) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1828253B9
        endif
		ProjectM.UI.PylonstationMenuMapper <>4__this14 = this.<>4__this
		UnityEngine.RectTransform subMenusParent2 = workstationMenu.SubMenusParent
		ProjectM.UI.PylonstationSubMenu pylonstationSubMenu = workstationMenu.PylonstationSubMenu

		ProjectM.UI.PylonstationSubMenu pylonstationSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.PylonstationSubMenu>(pylonstationSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		<>4__this14._PylonstationSubMenu = pylonstationSubMenu2
		ProjectM.UI.PylonstationMenuMapper <>4__this15 = this.<>4__this
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu2 = <>4__this15._PylonstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _PylonstationSubMenu2.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = <>4__this15.EntityManager

		fakeTooltip2.InitializeTooltip()
		ProjectM.UI.PylonstationMenuMapper <>4__this16 = this.<>4__this
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu3 = <>4__this16._PylonstationSubMenu
		ProjectM.UI.BloodFountainPenaltiesTooltip penaltiesTooltip = _PylonstationSubMenu3.PenaltiesTooltip

		Unity.Entities.EntityManager entityManager4 = <>4__this16.EntityManager
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem

		penaltiesTooltip.InitializeTooltip(entityManager4, gameDataSystem3, orCreateSystem, local5) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		ProjectM.UI.PylonstationMenuMapper <>4__this17 = this.<>4__this
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu4 = <>4__this17._PylonstationSubMenu
		System.Action`1<System.Int32> <>9__6 = this.<>9__6
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _PylonstationSubMenu4.InputInventorySelectionGroup

		if (<>9__6 != 0)
            goto INSN_182825260
        endif
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<OnStartRunning>b__6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.<>9__6 = action

		INSN_182825260:
		this.<>9__6 = action
		System.Action`1<System.Int32> <>9__7 = this.<>9__7

		if (<>9__7 != 0)
            goto INSN_1828252B9
        endif
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(this, {'<OnStartRunning>b__7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.<>9__7 = action2

		INSN_1828252B9:
		this.<>9__7 = action2
		ProjectM.UI.PylonstationMenuMapper <>4__this18 = this.<>4__this
		ProjectM.UISoundMapping soundMapping = workstationMenu.SoundMapping

		Unity.Entities.EntityManager entityManager5 = <>4__this18.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> <>9__8 = this.<>9__8

		if (<>9__8 != 0)
            goto INSN_18282532D
        endif
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'<OnStartRunning>b__8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.<>9__8 = func4

		INSN_18282532D:

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag(entityManager5, inputInventorySelectionGroup, func4, soundMapping) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getFromInventory, UISoundMapping soundMapping)
		ProjectM.UI.PylonstationMenuMapper <>4__this19 = this.<>4__this

		Unity.Entities.EntityManager entityManager6 = <>4__this19.EntityManager
		System.Func`1<ProjectM.Network.NetworkId> <>9__9 = this.<>9__9

		if (<>9__9 != 0)
            goto INSN_18282539F
        endif
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'<OnStartRunning>b__9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.<>9__9 = func5

		INSN_18282539F:

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag(entityManager6, inputInventorySelectionGroup, func5, soundMapping) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getToInventory, UISoundMapping soundMapping)

		INSN_1828253B9:
		ProjectM.UI.PylonstationMenuMapper <>4__this20 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this20.EntityManager

		Unity.Entities.Entity entity = <>4__this20.CreateEntity()
		<>4__this20._InventorySubMenuEntity = entity
		ProjectM.UI.PylonstationMenuMapper <>4__this21 = this.<>4__this

		Unity.Entities.EntityManager entityManager8 = <>4__this21.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this22 = this.<>4__this
		ProjectM.UI.InventorySubMenu _InventorySubMenu9 = <>4__this22._InventorySubMenu
		Unity.Entities.Entity _InventorySubMenuEntity = <>4__this22._InventorySubMenuEntity

		<>4__this21.AddComponentObject(_InventorySubMenuEntity, _InventorySubMenu9) //(Entity entity, Object componentData)
		ProjectM.UI.PylonstationMenuMapper <>4__this23 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this23.EntityManager

		Unity.Entities.Entity entity2 = <>4__this23.CreateEntity()
		<>4__this23._PylonstationSubMenuEntity = entity2
		ProjectM.UI.PylonstationMenuMapper <>4__this24 = this.<>4__this

		Unity.Entities.EntityManager entityManager10 = <>4__this24.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this25 = this.<>4__this
		ProjectM.UI.PylonstationSubMenu _PylonstationSubMenu5 = <>4__this25._PylonstationSubMenu
		Unity.Entities.Entity _PylonstationSubMenuEntity = <>4__this25._PylonstationSubMenuEntity

		<>4__this24.AddComponentObject(_PylonstationSubMenuEntity, _PylonstationSubMenu5) //(Entity entity, Object componentData)
		ProjectM.UI.PylonstationMenuMapper <>4__this26 = this.<>4__this

		Unity.Entities.EntityManager entityManager11 = <>4__this26.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this27 = this.<>4__this

		System.Boolean boolean5 = <>4__this26.AddComponentData<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>()
		ProjectM.UI.PylonstationMenuMapper <>4__this28 = this.<>4__this
		ulong local153 = 0

		Unity.Entities.EntityManager entityManager12 = <>4__this28.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = <>4__this28.GetBuffer<Unity.Entities.LinkedEntityGroup>(local153) //(Entity entity)
		ProjectM.UI.PylonstationMenuMapper <>4__this29 = this.<>4__this
		Unity.Entities.Entity _InventorySubMenuEntity2 = <>4__this29._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		ProjectM.UI.PylonstationMenuMapper <>4__this30 = this.<>4__this
		Unity.Entities.Entity _PylonstationSubMenuEntity2 = <>4__this30._PylonstationSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _PylonstationSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	Unity.Entities.Entity <OnStartRunning>b__4()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		Unity.Entities.Entity localUserEntity = ProjectM.EntitiesHelper.GetLocalUserEntity(entityManager) //(EntityManager entityManager)
		return localUserEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	Unity.Entities.Entity <OnStartRunning>b__5()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this._Target
		return _Target
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__2()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this

		Unity.Entities.Entity localPlayer = <>4__this2.GetLocalPlayer()
		ProjectM.UI.PylonstationMenuMapper <>4__this3 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this3._Target

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, localPlayer, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__3()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this

		Unity.Entities.Entity localPlayer = <>4__this2.GetLocalPlayer()

		ProjectM.EventHelper.SortAllItems(entityManager, localPlayer) //(EntityManager entityManager, Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__6(System.Int32 itemIndex)
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this2._Target

		System.Boolean boolean = .HasComponent<ProjectM.Pylonstation>(_Target) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.PylonstationMenuMapper <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager
		    ProjectM.UI.PylonstationMenuMapper <>4__this4 = this.<>4__this
		    Unity.Entities.Entity _Target2 = <>4__this4._Target

		    Unity.Entities.Entity localPlayer = <>4__this4.GetLocalPlayer()

		    System.Boolean boolean2 = ProjectM.EventHelper.TryMoveToInventory(entityManager2, _Target2, itemIndex, localPlayer, local17) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	System.Void <OnStartRunning>b__7(System.Int32 itemIndex)
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this2._Target

		System.Boolean boolean = .HasComponent<ProjectM.InventoryOwner>(_Target) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.PylonstationMenuMapper <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager
		    ProjectM.UI.PylonstationMenuMapper <>4__this4 = this.<>4__this
		    Unity.Entities.Entity _Target2 = <>4__this4._Target

		    System.Boolean boolean2 = .HasComponent<ProjectM.Pylonstation>(_Target2) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.UI.PylonstationMenuMapper <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this5.EntityManager
		        ProjectM.UI.PylonstationMenuMapper <>4__this6 = this.<>4__this
		        Unity.Entities.Entity _Target3 = <>4__this6._Target

		        ProjectM.EventHelper.TrySplitItem(entityManager3, itemIndex, _Target3) //(EntityManager entityManager, Int32 index, Entity targetInventory)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	ProjectM.Network.NetworkId <OnStartRunning>b__8()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this2._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationMenuMapper/<>c__DisplayClass15_0
	ProjectM.Network.NetworkId <OnStartRunning>b__9()
		ProjectM.UI.PylonstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		ProjectM.UI.PylonstationMenuMapper <>4__this2 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this2._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData
		throw new System.NullReferenceException()


