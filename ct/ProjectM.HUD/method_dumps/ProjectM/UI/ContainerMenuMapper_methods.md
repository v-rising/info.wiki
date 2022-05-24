Type: ContainerMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		analogFlags.value__ = constant6

		if (local4 == 1)
		    analogFlags.value__ = constant6
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField = _ContainerSubMenu.TagEditInputField
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditInputField, local8) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1829AB242
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField2 = _ContainerSubMenu2.TagEditInputField

		if (tagEditInputField2.m_AllowInput == False)
            goto INSN_1829AB242
        endif

		INSN_1829AB242:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu3 = this._ContainerSubMenu
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ContainerSubMenu3, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1829AB28D
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu4 = this._ContainerSubMenu

		System.Boolean isHovered = _ContainerSubMenu4.IsHovered()

		if (isHovered != False)
            goto INSN_1829AB2D4
        endif

		INSN_1829AB28D:
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_InventorySubMenu, local21) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1829AB2E1
        endif
		ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		System.Boolean isHovered2 = _InventorySubMenu2.IsHovered()

		if (isHovered2 == False)
            goto INSN_1829AB2E1
        endif

		INSN_1829AB2D4:

		INSN_1829AB2E1:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu5 = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu5.TagEditPopupNode

		UnityEngine.GameObject gameObject = tagEditPopupNode.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy == False)
            goto INSN_1829AB317
        endif

		INSN_1829AB317:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.InventorySubMenu local2 = this._ContainerSubMenu
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean local5 = UnityEngine.Object.op_Inequality(local2, local4) //(Object x, Object y)

		if (local5 != False)
		    ProjectM.UI.InventorySubMenu local6 = this._ContainerSubMenu
		    TMPro.TMP_InputField local7 = local6.TagEditInputField
		    ulong local8 = 0
		    ulong local9 = 0

		    System.Boolean local10 = UnityEngine.Object.op_Inequality(local7, local9) //(Object x, Object y)

		    if (local10 != False)
		        ProjectM.UI.InventorySubMenu local11 = this._ContainerSubMenu
		        TMPro.TMP_InputField local12 = local11.TagEditInputField

		        if (local12.m_AllowInput != False)
                    goto INSN_1829AB7F6
                endif
		        UnityEngine.RectTransform local13 = local11.TagEditPopupNode
		        ulong local14 = 0

		        UnityEngine.GameObject local15 = local13.gameObject
		        ulong local16 = 0

		        System.Boolean local17 = local15.activeInHierarchy

		        if (local17 != False)
		            ulong local18 = 0
		            System.Int64 local19 = 0x40000000

		            System.Boolean local20 = inputState.IsInputUp()

		            if (local20 != False)
		                ProjectM.UI.InventorySubMenu local21 = this._ContainerSubMenu
		                UnityEngine.RectTransform local22 = local21.TagEditPopupNode
		                ulong local23 = 0

		                UnityEngine.GameObject local24 = local22.gameObject
		                ulong local25 = 0
		                ulong local26 = 0

		                StunShared.UI.UIHelper.SetActive(local24, local26) //(GameObject gameObject, Boolean isActive)
		            endif
                    
		            ProjectM.UI.InventorySubMenu local27 = this._ContainerSubMenu
		            ulong local28 = 0
		            ulong local29 = 0

		            System.Boolean local30 = UnityEngine.Object.op_Inequality(local27, local29) //(Object x, Object y)

		            if (local30 == False)
                        goto INSN_1829AB61D
                    endif
		            ProjectM.UI.InventorySubMenu local31 = this._ContainerSubMenu
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local32 = local31.InventorySelectionGroup

		            if ( == 0)
                        goto INSN_1829AB61D
                    endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ItemData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local12[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local12[1] = componentType2

		[instruction error - managed method being called is null]
		this._GetItemDatasQuery = constant38
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.ContainerMenu>()
		local22[0] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant45

		base.RequireForUpdate()
		ulong local27 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local27
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		this._SalvageList = list
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.InventorySubMenu _InventorySubMenu = this._InventorySubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InventorySubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _InventorySubMenu2 = this._InventorySubMenu

		    UnityEngine.GameObject gameObject = _InventorySubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ContainerSubMenu, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1829AC0D5
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu

		UnityEngine.GameObject gameObject2 = _ContainerSubMenu2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_1829AC0D5:

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local8 = 507

		_InputSystem.AddInputContext(this, world, local8) //(IInputContext inputContext, World contextOwner, Int32 order)

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local13 = 0

		    .ScheduleTimeInitialize(this) //(ContainerMenuMapper componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>ContainerMenuInitData_entityQuery = this.<>ContainerMenuInitData_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>ContainerMenuInitData_profilerMarker = this.<>ContainerMenuInitData_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData>(local13, <>ContainerMenuInitData_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local21 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local13) //(IntPtr markerPtr)

		    if (constant16 != 0)
                goto INSN_1829AC4E5
            endif

		    if (local21 != 0)
		        System.UInt32 local23 = local21 - 1
		    endif
            

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(<>ContainerMenuInitData_entityQuery) //(EntityQuery entityQuery)
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ContainerMenuInit_entityQuery = this.<>ContainerMenuInit_entityQuery
		Unity.Profiling.ProfilerMarker <>ContainerMenuInit_profilerMarker = this.<>ContainerMenuInit_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>ContainerMenuInit_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant26 != 0)
            goto INSN_1829AC4F0
        endif
		  = local4.
		  = local4.
		 += 24
		  = local4.
		 += 16

		.ResetState()

		.ResetState()
		ulong local40 = 0
		System.Int64 local41 = 1

		.SetFocused(local41, local40) //(Boolean focus, Direction direction)
		ulong local43 = 0
		ulong local44 = 0

		.SetFocused(local44, local43) //(Boolean focus, Direction direction)
		return
		throw new System.NullReferenceException()

		INSN_1829AC4E5:

		INSN_1829AC4F0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopInteractingWithObjectEvent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 256
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.UI.UIDataSystem local6 = this._UIDataSystem
		Unity.Entities.Entity local7 = local6.LocalUser.ControlledEntity
		ProjectM.UI.UIDataSystem/LocalUserData local8 = local6.LocalUser
		ulong local9 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local10 = base.Entities
		ulong local11 = 0
		ulong local12 = 0

		.ScheduleTimeInitialize()
		ulong local13 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local14 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local15 = 0
		Unity.Profiling.ProfilerMarker local16 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		ulong local17 = 0

		.Execute(this, local14) //(ComponentSystemBase componentSystem, EntityQuery query)
		ulong local18 = 0
		ulong local19 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		if (constant14 == 0)
		    ulong local20 = 0

		    .WriteToDisplayClass()
		    ulong local21 = 0
		    ulong local22 = 0

		    System.Boolean local23 = UnityEngine.Object.op_Inequality()

		    if (local23 != False)
		          = local23.
		        ulong local24 = 0
		        ulong local25 = 0

		        System.Boolean local26 = UnityEngine.Object.op_Inequality()

		        if (local26 != False)
		            ulong local27 = 0
		            ulong local28 = 0
		            ulong local29 = 0
		            ulong local30 = 0

		            Unity.Entities.EntityManager local31 = .EntityManager

		            System.Boolean local32 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(local31, local30, local1) //(EntityManager entityManager, Entity entity, T& component)

		            if (local32 != False)
		                ulong local33 = 0

		                Unity.Entities.EntityManager local34 = .EntityManager

		                System.Boolean local35 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(local34, local33, local1) //(EntityManager entityManager, Entity entity, T& component)

		                if (local35 != False)
		                    ulong local36 = 0

		                    Unity.Entities.EntityManager local37 = .EntityManager

		                    System.Boolean local38 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(local37, local7, local1) //(EntityManager entityManager, Entity entity, T& component)

		                    if (local38 != False)
		                        ulong local39 = 0

		                        ProjectM.TeamChecker local40 = ProjectM.TeamChecker.Create()
		                        System.Int64 local41 = 2
		                        System.Int32 local42 = local40._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._ContainerContextEntriesCache = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_0(Unity.Entities.Entity entity, ProjectM.UI.ContainerMenu/InitData& initData)
		this._Target = constant1
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		this._InteractBuff = interactBuff
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_1(Unity.Entities.Entity entity, ProjectM.UI.ContainerMenu container)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = container.SubMenusParent
		    ProjectM.UI.InventorySubMenu inventorySubMenu = container.InventorySubMenu

		    ProjectM.UI.InventorySubMenu inventorySubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(inventorySubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._InventorySubMenu = inventorySubMenu2
		    ulong local11 = 0

		    ..ctor(local11) //(T value)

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

		    func..ctor(this, {'<OnStartRunning>b__21_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func2 = new System.Func`1<Unity.Entities.Entity>()

		    func2..ctor(this, {'<OnStartRunning>b__21_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`1<Unity.Entities.Entity> func3 = new System.Func`1<Unity.Entities.Entity>()

		    func3..ctor(this, {'<OnStartRunning>b__21_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    func3.InitSettings()

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    this.InitializeTooltip(entityManager, _GameDataSystem, _PrefabCollectionSystem, local4) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		      = entityManager.

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		          = boolean2.

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		        this.InitializeTooltip(entityManager2, _GameDataSystem2, _PrefabCollectionSystem2) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		    endif
            
		      = boolean2.

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		    if (boolean3 == False)
                goto INSN_1829ADA2E
            endif
		      = boolean3.
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<OnStartRunning>b__21_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    unityAction.AddListener(unityAction) //(UnityAction call)

		    INSN_1829ADA2E:
		      = unityAction.

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		    if (boolean4 == False)
                goto INSN_1829ADACD
            endif
		      = boolean4.
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'<OnStartRunning>b__21_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    unityAction2.AddListener(unityAction2) //(UnityAction call)

		    INSN_1829ADACD:
		      = unityAction2.

		    unityAction2.interactable = True
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		ulong local47 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(_ContainerSubMenu, local47) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1829AE34D
        endif
		UnityEngine.RectTransform subMenusParent2 = container.SubMenusParent
		ProjectM.UI.InventorySubMenu containerSubMenu = container.ContainerSubMenu

		ProjectM.UI.InventorySubMenu inventorySubMenu3 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.InventorySubMenu>(containerSubMenu, subMenusParent2) //(T prefab, RectTransform anchor)
		this._ContainerSubMenu = inventorySubMenu3
		ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		ulong local53 = 0
		ulong local54 = 0

		..ctor(local54) //(T value)

		_ContainerSubMenu2.InitSettings()
		ProjectM.UI.InventorySubMenu _ContainerSubMenu3 = this._ContainerSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip = _ContainerSubMenu3.FakeTooltip

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		fakeTooltip.InitializeTooltip()
		ProjectM.UI.InventorySubMenu _ContainerSubMenu4 = this._ContainerSubMenu
		ProjectM.UI.AbilityTooltip abilityTooltip = _ContainerSubMenu4.AbilityTooltip
		ulong local65 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(abilityTooltip, local65) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_1829ADCF2
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu5 = this._ContainerSubMenu
		ProjectM.UI.AbilityTooltip abilityTooltip2 = _ContainerSubMenu5.AbilityTooltip

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem
		ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		abilityTooltip2.InitializeTooltip(entityManager4, _GameDataSystem3, _PrefabCollectionSystem3) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)

		INSN_1829ADCF2:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu6 = this._ContainerSubMenu
		ProjectM.UI.BurnContainer burnContainerUI = _ContainerSubMenu6.BurnContainerUI
		ulong local76 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(burnContainerUI, local76) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_1829ADE10
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu7 = this._ContainerSubMenu
		ProjectM.UI.BurnContainer burnContainerUI2 = _ContainerSubMenu7.BurnContainerUI
		UnityEngine.UI.Button toggleButton_Active = burnContainerUI2.ToggleButton_Active
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = toggleButton_Active.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<OnStartRunning>b__21_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.InventorySubMenu _ContainerSubMenu8 = this._ContainerSubMenu
		ProjectM.UI.BurnContainer burnContainerUI3 = _ContainerSubMenu8.BurnContainerUI
		UnityEngine.UI.Button toggleButton_Inactive = burnContainerUI3.ToggleButton_Inactive
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = toggleButton_Inactive.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<OnStartRunning>b__21_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction4) //(UnityAction call)

		INSN_1829ADE10:

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ProjectM.UI.InventorySubMenu _ContainerSubMenu9 = this._ContainerSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag()

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		ProjectM.UI.InventorySubMenu _ContainerSubMenu10 = this._ContainerSubMenu
		System.Func`1<ProjectM.Network.NetworkId> func5 = new System.Func`1<ProjectM.Network.NetworkId>()

		func5..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag()
		ProjectM.UI.InventorySubMenu _ContainerSubMenu11 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton takeAllButton = _ContainerSubMenu11.TakeAllButton
		ulong local106 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(takeAllButton, local106) //(Object x, Object y)

		if (boolean8 == False)
            goto INSN_1829ADF83
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu12 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton takeAllButton2 = _ContainerSubMenu12.TakeAllButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = takeAllButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<OnStartRunning>b__21_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction5) //(UnityAction call)

		INSN_1829ADF83:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu13 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton sortButton = _ContainerSubMenu13.SortButton
		ulong local117 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(sortButton, local117) //(Object x, Object y)

		if (boolean9 == False)
            goto INSN_1829AE025
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu14 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton sortButton2 = _ContainerSubMenu14.SortButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = sortButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'<OnStartRunning>b__21_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction6) //(UnityAction call)

		INSN_1829AE025:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu15 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton openTagEditButton = _ContainerSubMenu15.OpenTagEditButton
		ulong local128 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(openTagEditButton, local128) //(Object x, Object y)

		if (boolean10 == False)
            goto INSN_1829AE0C7
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu16 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton openTagEditButton2 = _ContainerSubMenu16.OpenTagEditButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = openTagEditButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'<OnStartRunning>b__21_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction7) //(UnityAction call)

		INSN_1829AE0C7:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu17 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton saveTagButton = _ContainerSubMenu17.SaveTagButton
		ulong local139 = 0

		System.Boolean boolean11 = UnityEngine.Object.op_Inequality(saveTagButton, local139) //(Object x, Object y)

		if (boolean11 == False)
            goto INSN_1829AE169
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu18 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton saveTagButton2 = _ContainerSubMenu18.SaveTagButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = saveTagButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'<OnStartRunning>b__21_12' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction8) //(UnityAction call)

		INSN_1829AE169:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu19 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton closeTagEditButton = _ContainerSubMenu19.CloseTagEditButton
		ulong local150 = 0

		System.Boolean boolean12 = UnityEngine.Object.op_Inequality(closeTagEditButton, local150) //(Object x, Object y)

		if (boolean12 == False)
            goto INSN_1829AE20B
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu20 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton closeTagEditButton2 = _ContainerSubMenu20.CloseTagEditButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = closeTagEditButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		unityAction9..ctor(this, {'<OnStartRunning>b__21_13' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction9) //(UnityAction call)

		INSN_1829AE20B:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu21 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField = _ContainerSubMenu21.TagEditInputField
		ulong local161 = 0

		System.Boolean boolean13 = UnityEngine.Object.op_Inequality(tagEditInputField, local161) //(Object x, Object y)

		if (boolean13 == False)
            goto INSN_1829AE349
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu22 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField2 = _ContainerSubMenu22.TagEditInputField
		System.Int32 1 = 1

		tagEditInputField2.lineLimit = 1
		ProjectM.UI.InventorySubMenu _ContainerSubMenu23 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField3 = _ContainerSubMenu23.TagEditInputField
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = tagEditInputField3.m_OnSubmit
		UnityEngine.Events.UnityAction`1<System.String> unityAction10 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction10..ctor(this, {'<OnStartRunning>b__21_14' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnSubmit.AddListener(unityAction10) //(UnityAction`1 call)
		ProjectM.UI.InventorySubMenu _ContainerSubMenu24 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField4 = _ContainerSubMenu24.TagEditInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = tagEditInputField4.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction11 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction11..ctor(this, {'<OnStartRunning>b__21_15' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction11) //(UnityAction`1 call)

		INSN_1829AE349:

		INSN_1829AE34D:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu25 = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu25.TagEditPopupNode
		ulong local177 = 0

		System.Boolean boolean14 = UnityEngine.Object.op_Inequality(tagEditPopupNode, local177) //(Object x, Object y)

		if (boolean14 == False)
            goto INSN_1829AE3AE
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu26 = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode2 = _ContainerSubMenu26.TagEditPopupNode
		ulong local181 = 0

		[instruction error - managed method being called is null]

		INSN_1829AE3AE:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		this._InventorySubMenuEntity = entity

		Unity.Entities.EntityManager entityManager8 = base.EntityManager
		Unity.Entities.Entity _InventorySubMenuEntity = this._InventorySubMenuEntity

		this.AddComponentObject(_InventorySubMenuEntity, local181) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.Entity entity2 = this.CreateEntity()
		this._ContainerSubMenuEntity = entity2

		Unity.Entities.EntityManager entityManager10 = base.EntityManager
		ProjectM.UI.InventorySubMenu _ContainerSubMenu27 = this._ContainerSubMenu
		Unity.Entities.Entity _ContainerSubMenuEntity = this._ContainerSubMenuEntity

		this.AddComponentObject(_ContainerSubMenuEntity, _ContainerSubMenu27) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		System.Boolean boolean15 = this.AddComponentData<ProjectM.UI.InventorySubMenuMapper/InventoryTarget>()
		ulong local205 = 0

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local205) //(Entity entity)
		Unity.Entities.Entity _InventorySubMenuEntity2 = this._InventorySubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = _InventorySubMenuEntity2.Add(buffer) //(T elem)
		Unity.Entities.Entity _ContainerSubMenuEntity2 = this._ContainerSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int322 = _ContainerSubMenuEntity2.Add(int32) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__21_4()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem.LocalUser
		return localUser
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__21_5()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity
		return controlledEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	Unity.Entities.Entity <OnStartRunning>b__21_6()
		Unity.Entities.Entity _Target = this._Target
		return _Target



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_2()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity _Target = this._Target
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		ProjectM.EventHelper.TrySmartMergeItems(entityManager, controlledEntity, _Target) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_3()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		ProjectM.EventHelper.SortAllItems(entityManager, controlledEntity) //(EntityManager entityManager, Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_7()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleRefining(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_8()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryToggleRefining(entityManager, _Target) //(EntityManager entityManager, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_9()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryMoveAllItems(entityManager, _Target, controlledEntity) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_10()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.SortAllItems(entityManager, _Target) //(EntityManager entityManager, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_11()
		ulong local1 = 0
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu.TagEditPopupNode
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditPopupNode, local5) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _Target = this._Target

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(entityManager, _Target, local1) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        System.String string = .ToString()
		        this._PrevContainerTag = string
		        ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		        UnityEngine.RectTransform tagEditPopupNode2 = _ContainerSubMenu2.TagEditPopupNode

		        [instruction error - managed method being called is null]
		        ProjectM.UI.InventorySubMenu _ContainerSubMenu3 = this._ContainerSubMenu
		        TMPro.TMP_InputField tagEditInputField = _ContainerSubMenu3.TagEditInputField
		        System.String _PrevContainerTag = this._PrevContainerTag

		        tagEditInputField.text = _PrevContainerTag

		        tagEditInputField.Select()
		        ProjectM.UI.InventorySubMenu _ContainerSubMenu4 = this._ContainerSubMenu
		        ProjectM.UI.SimpleStunButton saveTagButton = _ContainerSubMenu4.SaveTagButton
		        ulong local23 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(saveTagButton, local23) //(Object x, Object y)

		        if (boolean3 != False)
		            ProjectM.UI.InventorySubMenu _ContainerSubMenu5 = this._ContainerSubMenu
		            ProjectM.UI.SimpleStunButton saveTagButton2 = _ContainerSubMenu5.SaveTagButton
		            ulong local28 = 0

		            saveTagButton2.interactable = local28
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_12()

		if (constant2 == 0)
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField = _ContainerSubMenu.TagEditInputField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditInputField, local5) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1829AD010
        endif
		ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		TMPro.TMP_InputField tagEditInputField2 = _ContainerSubMenu2.TagEditInputField
		System.Int32 2 = 2

		System.Boolean boolean2 = Project.Shared.ValidNameChecker.TryStripRegexPattern()
		System.Int32 1 = 1

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()

		if (validNameResult != 1)
            goto INSN_1829ACFF6
        endif
		ulong local14 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local17 = 0

		..ctor(local14) //(String source)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = this.GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.InteractEvents_Client/RenameInteractable>()

		INSN_1829ACFF6:
		ProjectM.UI.InventorySubMenu _ContainerSubMenu3 = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu3.TagEditPopupNode
		ulong local26 = 0

		StunShared.UI.UIHelper.SetActive(tagEditPopupNode, local26) //(RectTransform transform, Boolean isActive)

		INSN_1829AD010:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_13()
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu.TagEditPopupNode
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditPopupNode, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		    UnityEngine.RectTransform tagEditPopupNode2 = _ContainerSubMenu2.TagEditPopupNode
		    ulong local9 = 0

		    StunShared.UI.UIHelper.SetActive(tagEditPopupNode2, local9) //(RectTransform transform, Boolean isActive)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_14(System.String x)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()
		System.Int32 1 = 1

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()

		if (validNameResult == 1)
		    ulong local6 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local9 = 0

		    ..ctor(local6) //(String source)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _Target = this._Target

		    ProjectM.Network.NetworkId componentData = this.GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.InteractEvents_Client/RenameInteractable>()
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		UnityEngine.RectTransform tagEditPopupNode = _ContainerSubMenu.TagEditPopupNode
		ulong local18 = 0

		StunShared.UI.UIHelper.SetActive(tagEditPopupNode, local18) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void <OnStartRunning>b__21_15(System.String x)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    ProjectM.UI.InventorySubMenu _ContainerSubMenu = this._ContainerSubMenu
		    TMPro.TMP_InputField tagEditInputField = _ContainerSubMenu.TagEditInputField

		    tagEditInputField.SetTextWithoutNotify()
		endif
        
		ProjectM.UI.InventorySubMenu _ContainerSubMenu2 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton saveTagButton = _ContainerSubMenu2.SaveTagButton
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(saveTagButton, local10) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1829AD417
        endif
		System.String _PrevContainerTag = this._PrevContainerTag
		System.Int32 2 = 2

		System.Boolean boolean3 = .Equals(_PrevContainerTag, 2) //(String value, StringComparison comparisonType)

		if (boolean3 == False)
            goto INSN_1829AD3BA
        endif

		INSN_1829AD3BA:
		System.Int32 1 = 1

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()
		System.Boolean local19 = validNameResult == 1
		ProjectM.UI.InventorySubMenu _ContainerSubMenu3 = this._ContainerSubMenu
		ProjectM.UI.SimpleStunButton saveTagButton2 = _ContainerSubMenu3.SaveTagButton

		saveTagButton2.interactable = local19

		INSN_1829AD417:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu/InitData>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>ContainerMenuInitData_entityQuery = constant30
		this._InitMenuQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ContainerMenuInitData", {'constant37' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ContainerMenuInitData_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu>()
		local17[0] = componentType2
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		ulong local20 = 0
		ulong local21 = 0
		System.Int32 constant59 = 1
		this.<>ContainerMenuInit_entityQuery = constant58

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ContainerMenuInit", {'constant59' (constant value of type System.UInt16)}, local20, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ContainerMenuInit_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local23 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local23[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu>()
		local26[0] = componentType3
		entityQueryDesc3.All = local26

		[instruction error - managed method being called is null]
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant82 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant81

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant82' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForContainerMenuInitData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu/InitData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForContainerMenuInit_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ContainerMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


