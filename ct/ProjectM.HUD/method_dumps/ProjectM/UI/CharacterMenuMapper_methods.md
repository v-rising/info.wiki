Type: CharacterMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.CharacterMenuTab _CurrentTab = this._CurrentTab

		if (_CurrentTab < 1)
		    this._CurrentTab = 1
		else

		    if (_CurrentTab > 3)
		        this._CurrentTab = 3
		    endif
            
		    ProjectM.InputFlag inputsDown = inputState.InputsDown
		    this._InputState = constant3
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
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CharacterMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant19

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnStartRunning()
		this._PreviousTab = 0
		this._CurrentTab = 1

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__12_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.CharacterMenu/InitData>()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local18 = 508

		_InputSystem.AddInputContext(this, world, local18) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.CharacterMenu _CharacterMenu = this._CharacterMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CharacterMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.CharacterMenu _CharacterMenu2 = this._CharacterMenu

		    UnityEngine.GameObject gameObject = _CharacterMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _CurrentMenuEntity = this._CurrentMenuEntity

		.DestroyEntity(_CurrentMenuEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.CharacterMenu _CharacterMenu = this._CharacterMenu
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_CharacterMenu, local6) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(this, {'<OnUpdate>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.UI.CharacterMenu>()
		    ProjectM.UI.CharacterMenu _CharacterMenu2 = this._CharacterMenu
		    ulong local22 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_CharacterMenu2, local22) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.UI.CharacterMenu _CharacterMenu3 = this._CharacterMenu
		        TabButton equipmentTabButton = _CharacterMenu3.EquipmentTabButton
		        UnityEngine.UI.Button button = equipmentTabButton.Button
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = button.m_OnClick
		        UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		        unityAction..ctor(this, {'<OnUpdate>b__15_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick.AddListener(unityAction) //(UnityAction call)
		        ProjectM.UI.CharacterMenu _CharacterMenu4 = this._CharacterMenu
		        TabButton buildTabButton = _CharacterMenu4.BuildTabButton
		        UnityEngine.UI.Button button2 = buildTabButton.Button
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = button2.m_OnClick
		        UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		        unityAction2..ctor(this, {'<OnUpdate>b__15_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		        ProjectM.UI.CharacterMenu _CharacterMenu5 = this._CharacterMenu
		        TabButton spellsTabButton = _CharacterMenu5.SpellsTabButton
		        UnityEngine.UI.Button button3 = spellsTabButton.Button
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = button3.m_OnClick
		        UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		        unityAction3..ctor(this, {'<OnUpdate>b__15_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		        ProjectM.UI.CharacterMenu _CharacterMenu6 = this._CharacterMenu
		        System.Action onDisabled = _CharacterMenu6.OnDisabled
		        System.Action action = new System.Action()

		        action..ctor(this, {'OnCharacterMenuDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Combine(onDisabled, action) //(Delegate a, Delegate b)
		        ulong local51 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_18299B45C
                    endif
		        endif
                
		        _CharacterMenu6.OnDisabled = local51
		    endif
            
		    ProjectM.UI.CharacterMenu _CharacterMenu7 = this._CharacterMenu
		    ulong local54 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(_CharacterMenu7, local54) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_18299B434
            endif
		    ProjectM.UI.CharacterMenu _CharacterMenu8 = this._CharacterMenu
		    UnityEngine.GameObject[] controllerInputContexts = _CharacterMenu8.ControllerInputContexts
		    System.Boolean local58 = this._InputState == 1

		    StunShared.UI.UIHelper.SetActive(controllerInputContexts, local58) //(GameObject[] gameObjects, Boolean isActive)
		    ProjectM.UI.CharacterMenu _CharacterMenu9 = this._CharacterMenu
		    TabButton equipmentTabButton2 = _CharacterMenu9.EquipmentTabButton
		    System.Boolean local62 = this._CurrentTab == 1

		    equipmentTabButton2.RefreshData()
		    ProjectM.UI.CharacterMenu _CharacterMenu10 = this._CharacterMenu
		    TabButton buildTabButton2 = _CharacterMenu10.BuildTabButton
		    System.Boolean local66 = this._CurrentTab == 2

		    buildTabButton2.RefreshData()
		    ProjectM.UI.CharacterMenu _CharacterMenu11 = this._CharacterMenu
		    TabButton spellsTabButton2 = _CharacterMenu11.SpellsTabButton
		    System.Boolean local70 = this._CurrentTab == 3

		    spellsTabButton2.RefreshData()
		    ProjectM.UI.CharacterMenuTab _CurrentTab = this._CurrentTab

		    if (this._PreviousTab == _CurrentTab)
                goto INSN_18299B42E
            endif

		    if (_CurrentTab != 1)
                goto INSN_18299B282
            endif
		    ProjectM.UI.CharacterMenu _CharacterMenu12 = this._CharacterMenu

		    INSN_18299B282:

		    if (_CurrentTab != 2)
                goto INSN_18299B29D
            endif
		    ProjectM.UI.CharacterMenu _CharacterMenu13 = this._CharacterMenu

		    INSN_18299B29D:

		    if (_CurrentTab != 3)
                goto INSN_18299B2B6
            endif
		    ProjectM.UI.CharacterMenu _CharacterMenu14 = this._CharacterMenu
		    ProjectM.UI.BuildMenu spellsMenu = _CharacterMenu14.SpellsMenu

		    INSN_18299B2B6:
		    ProjectM.UI.HUDMenu _CurrentTabInstance = this._CurrentTabInstance
		    ulong local82 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_CurrentTabInstance, local82) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_18299B30E
            endif
		    ulong local84 = 0
		    ProjectM.UI.HUDMenu _CurrentTabInstance2 = this._CurrentTabInstance

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>(_CurrentTabInstance2, local84) //(T behaviour, Boolean isActive)
		    this._CurrentTabInstance = 0

		    INSN_18299B30E:
		    Unity.Entities.Entity _CurrentMenuEntity = this._CurrentMenuEntity
		    ulong local88 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean4 == False)
                goto INSN_18299B351
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _CurrentMenuEntity2 = this._CurrentMenuEntity

		    .DestroyEntity(_CurrentMenuEntity2) //(Entity entity)

		    INSN_18299B351:
		    ulong local95 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(spellsMenu, local95) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_18299B42E
            endif
		    System.Collections.Generic.Dictionary`2<ProjectM.UI.CharacterMenuTab,ProjectM.UI.HUDMenu> _CachedTabs = this._CachedTabs

		    System.Boolean boolean6 = _CachedTabs.TryGetValue()

		    if (boolean6 != False)
                goto INSN_18299B3F7
            endif
		    ProjectM.UI.CharacterMenu _CharacterMenu15 = this._CharacterMenu
		    UnityEngine.RectTransform subMenuNode = _CharacterMenu15.SubMenuNode

		    ProjectM.UI.HUDMenu hUDMenu = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.HUDMenu>(spellsMenu, subMenuNode) //(T prefab, RectTransform anchor)
		    this._CurrentTabInstance = hUDMenu
		    System.Collections.Generic.Dictionary`2<ProjectM.UI.CharacterMenuTab,ProjectM.UI.HUDMenu> _CachedTabs2 = this._CachedTabs
		    throw new System.NullReferenceException()

		    INSN_18299B3F7:
		    ProjectM.UI.HUDMenu _CurrentTabInstance3 = this._CurrentTabInstance

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = _CurrentTabInstance3.CreateEntity(entityManager2) //(EntityManager entityManager)
		    ProjectM.UI.HUDMenu _CurrentTabInstance4 = this._CurrentTabInstance
		    System.Int64 local113 = 1
		    this._CurrentMenuEntity = entity

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>(_CurrentTabInstance4, local113) //(T behaviour, Boolean isActive)

		    INSN_18299B42E:
		    ProjectM.UI.CharacterMenuTab _CurrentTab2 = this._CurrentTab
		    this._PreviousTab = _CurrentTab2

		    INSN_18299B434:
		    return
		    throw new System.NullReferenceException()

		    INSN_18299B45C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnCharacterMenuDisabled()
		ProjectM.UI.HUDMenu _CurrentTabInstance = this._CurrentTabInstance
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CurrentTabInstance, local3) //(Object x, Object y)

		if (boolean != False)
		    ulong local5 = 0
		    ProjectM.UI.HUDMenu _CurrentTabInstance2 = this._CurrentTabInstance

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>(_CurrentTabInstance2, local5) //(T behaviour, Boolean isActive)
		    this._CurrentTabInstance = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.UI.CharacterMenuTab,ProjectM.UI.HUDMenu> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.UI.CharacterMenuTab,ProjectM.UI.HUDMenu>()

		dictionary..ctor()
		this._CachedTabs = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void <OnStartRunning>b__12_0(Unity.Entities.Entity entity, ProjectM.UI.CharacterMenu/InitData& initData)
		this._CurrentTab = constant1

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void <OnUpdate>b__15_0(Unity.Entities.Entity entity, ProjectM.UI.CharacterMenu menu)
		this._CharacterMenu = menu



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void <OnUpdate>b__15_1()

		if (this._InputState != 1)
		    this._CurrentTab = 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void <OnUpdate>b__15_2()

		if (this._InputState != 1)
		    this._CurrentTab = 2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void <OnUpdate>b__15_3()

		if (this._InputState != 1)
		    this._CurrentTab = 3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterMenuMapper
	System.Void OnCreateForCompiler()

		this.GetConsumedInputs()
		return


