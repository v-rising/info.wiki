Type: ServantInventorySubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 521) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(ServantInventorySubMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local15 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant18 == 0)
		      = local15.

		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup servantCoffinstationSubMenu_ChangeNamePopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup>(local8, local15) //(T prefab, RectTransform anchor)
		    ProjectM.UI.SimpleStunButton randomizeButton = servantCoffinstationSubMenu_ChangeNamePopup.RandomizeButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = randomizeButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor()

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup>()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void UpdateMenu(ProjectM.UI.ServantInventorySubMenu menu, Unity.Entities.Entity menuEntity)
		ProjectM.UISoundMapping soundMapping = menu.SoundMapping
		this._SoundMapping = soundMapping
		this._Menu = menu
		this._MenuEntity = menuEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget componentData = .GetComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)
		this._Target = componentData

		Unity.Entities.Entity connectedStationEntity = this.GetConnectedStationEntity(menuEntity) //(Entity menuEntity)
		this._Station = connectedStationEntity
		ProjectM.UI.ServantInventorySubMenu _Menu = this._Menu
		ProjectM.UI.SimpleStunButton unitInfo_EditNameButton = _Menu.UnitInfo_EditNameButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = unitInfo_EditNameButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'HandleEditNameClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)

		if ( != 0)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    System.Func`2<Unity.Entities.Entity,Unity.Entities.Entity> func = new System.Func`2<Unity.Entities.Entity,Unity.Entities.Entity>()

		    func..ctor(this, {'GetServantEntity' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> func2 = new System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId>()

		    func2..ctor(this, {'GetInventoryFromMenu' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ProjectM.UISoundMapping _SoundMapping = this._SoundMapping

		    ProjectM.UI.InventoryDragHelper.SetupServantInventorySubMenu(entityManager2, _PrefabCollectionSystem, menu, menuEntity, func, func2, _SoundMapping) //(EntityManager entityManager, PrefabCollectionSystem prefabCollectionSystem, ServantInventorySubMenu inventorySubMenu, Entity menuEntity, Func`2 getServantTarget, Func`2 getFromInventory, UISoundMapping soundMapping)
		endif
        
		ProjectM.UI.ServantInventorySubMenu _Menu2 = this._Menu
		ProjectM.UI.SimpleStunButton takeAllButton = _Menu2.TakeAllButton
		ulong local26 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(takeAllButton, local26) //(Object x, Object y)

		if (boolean == False)
            goto INSN_180C32F87
        endif
		ProjectM.UI.ServantInventorySubMenu _Menu3 = this._Menu
		ProjectM.UI.SimpleStunButton takeAllButton2 = _Menu3.TakeAllButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = takeAllButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<UpdateMenu>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		INSN_180C32F87:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ChangeNamePopup, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup2 = this._ChangeNamePopup

		    UnityEngine.GameObject gameObject = _ChangeNamePopup2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServantInventorySubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant26
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[3]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'User' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local9[2] = componentType4

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant36

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.UIDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem2
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServantPerkCollectionAccessor = constant51
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void HandleEditNameClicked()
		ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass24_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		Unity.Entities.Entity connectedStationEntity = this.GetConnectedStationEntity(_MenuEntity) //(Entity menuEntity)
		enumeratorInstance.targetWorkstationEntity = connectedStationEntity
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleEditNameClicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_ChangeNamePopup.Show(action) //(Action confirmAction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local6 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_180C31D3E
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists(local2) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_180C31D3E
            endif

		    System.Boolean boolean4 = .HasSingleton()

		    if (boolean4 == False)
                goto INSN_180C31D3E
            endif

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		    this._ServantPerkCollectionEntity = singletonEntity2
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.ServantCoffinstation componentData2 = .GetComponentData<ProjectM.ServantCoffinstation>()
		    System.Single convertionProgress = componentData2.ConvertionProgress
		      = componentData2.
		    System.Byte byte0010 = componentData2.ServantName.bytes.offset0016.byte0010
		    System.Byte byte00102 = componentData2.ServantName.bytes.offset0032.byte0010
		    System.Byte byte0058 = componentData2.ServantName.bytes.byte0058
		    System.Double recuperateEndTime = componentData2.RecuperateEndTime

		    System.Boolean boolean5 = .TryGetValue()

		    System.Boolean boolean6 = base.HasSingleton<ProjectM.ServerTime>()

		    if (boolean6 != False)

		        ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		    endif
            

		    Unity.Entities.World world = base.World

		    ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (entityManager2 != 0)
                goto INSN_180C31D51
            endif

		    .WriteToDisplayClass()
		else
		    ulong local53 = 0

		    [instruction error - managed method being called is null]
		    ulong local54 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_180C31D51:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Int32 GetItemCount(System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> itemSlotDatas)
		. = 18446744073709551614
		System.Int32 112 = 112
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = .HasValue()

		    if (boolean2 != False)
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (local14 != 0)
                goto INSN_180C309A1
            endif
		    return local4
		    throw new System.NullReferenceException()

		    INSN_180C309A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	Unity.Entities.Entity GetServantEntity(Unity.Entities.Entity menuEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget componentData = .GetComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void SetBasicPerkInfo(ProjectM.ManagedPerkData& perk, System.Boolean hasData, ProjectM.UI.ServantInventorySubMenu/BasicPerkInfo info)

		if (hasData == False)
		    LocalizedText text = info.Text

		    text.ForceSet("Unknown") //(String text)
		    UnityEngine.UI.Image icon = info.Icon
		    ulong local8 = 0

		    icon.sprite = local8
		    //UNKNOWN CLASS OFFSET READ HERE
		    info.ID = constant9
		    return
		endif
        
		LocalizedText text2 = info.Text
		//UNKNOWN CLASS OFFSET READ HERE

		text2.Set()
		UnityEngine.UI.Image icon2 = info.Icon
		//UNKNOWN CLASS OFFSET READ HERE
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	Unity.Entities.Entity GetConnectedStationEntity(Unity.Entities.Entity menuEntity)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget componentData = .GetComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.ServantConnectedCoffin componentData2 = .GetComponentData<ProjectM.ServantConnectedCoffin>()
		  = componentData2.

		System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	ProjectM.Network.NetworkId GetInventoryFromMenu(Unity.Entities.Entity menuEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget componentData = .GetComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Network.NetworkId componentData2 = .GetComponentData<ProjectM.Network.NetworkId>()
		return componentData2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	Unity.Entities.Entity GetTargetStationEntity()
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		Unity.Entities.Entity connectedStationEntity = this.GetConnectedStationEntity(_MenuEntity) //(Entity menuEntity)
		return connectedStationEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	ProjectM.Network.NetworkId GetLocalPlayerInventory()

		if (constant1 == 0)
		endif
        

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(localPlayer) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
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
                goto INSN_180C30B6C
            endif

		    if (local12 == 0)
                goto INSN_180C30B5A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_180C30B5A
            endif
		    return local2

		    INSN_180C30B5A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_180C30B6C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if ( > local2)
		endif
        
		throw new System.MissingMethodException()

		if (constant9 != 0)
            goto INSN_180C30C26
        endif
		return local2

		INSN_180C30C26:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_180C3276B
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_180C3276B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	static System.Void TryAddEquipmentItem(Unity.Entities.EntityManager entityManager, System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> gridSelectionList, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID itemHash, ProjectM.NetworkedEntity itemEntity, UnityEngine.Sprite slotTypeSprite)
		System.Int32 local6 = itemHash.GuidHash
		ulong local7 = 0
		System.Int32 112 = 112
		ulong local9 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		    System.Boolean boolean = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean != False)
		        ulong local14 = 0

		        System.Boolean boolean2 = .TryGetSyncedEntity(local7) //(Entity& entity)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager, local7, local14) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)
		            ulong local18 = 0
		        endif
                
		          = local7.

		        gridSelectionList.Add(local7) //(T item)
		        return
		    endif
            
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean TryFindFactionPerk(Unity.Entities.Entity unitEntity, ProjectM.ManagedPerkData& result)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.FactionReference component = .GetComponent<ProjectM.FactionReference>()
		  = component.
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		[instruction error - managed method being called is null]

		Unity.Entities.Entity item = .Item

		ProjectM.Faction component2 = base.GetComponent<ProjectM.Faction>(item) //(Entity entity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantFactionPerkElement> buffer = .GetBuffer<ProjectM.ServantFactionPerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantFactionPerkElement current = .Current

		    ProjectM.FactionBlobAsset value = .Value
		    ProjectM.FactionEnum membership = value.Membership

		    if (membership != current)
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		        ProjectM.FactionEnum local27 = current.Faction

		        System.Boolean boolean2 = .TryGet<ProjectM.ManagedPerkData>()

		        if (boolean2 != False)
		            result. = local3
		            local3 += 1
		        else
		            local3 += 1
		        endif
                

		        .Dispose()

		        if (constant42 != 0)
                    goto INSN_180C3264D
                endif

		        if (local3 == 0)
                    goto INSN_180C32630
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 184)
                    goto INSN_180C32630
                endif
		        return local5

		        INSN_180C32630:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180C3264D:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean TryFindBloodTypePerk(Unity.Entities.Entity unitEntity, ProjectM.ManagedPerkData& result)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.BloodConsumeSource component = .GetComponent<ProjectM.BloodConsumeSource>()
		System.Boolean canBeConsumed = component.CanBeConsumed

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantBloodTypePerkElement> buffer = .GetBuffer<ProjectM.ServantBloodTypePerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantBloodTypePerkElement current = .Current
		    ProjectM.PrefabGUID local20 = current.BloodType

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		        ProjectM.PrefabGUID local24 = current.BloodType

		        System.Boolean boolean2 = .TryGet<ProjectM.ManagedPerkData>(local24, local5) //(PrefabGUID prefabGUID, T& component)

		        if (boolean2 != False)
		            result. = local5
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (local8 != 0)
                    goto INSN_180C322E7
                endif

		        if (local5 == 0)
                    goto INSN_180C322BF
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 138)
                    goto INSN_180C322BF
                endif

		        INSN_180C322BF:
		        ulong local31 = 0
		        return local31
		        throw new System.NullReferenceException()

		        INSN_180C322E7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean TryGetUnitName(Unity.Entities.Entity unit, StunLocalization.LocalizationKey& result)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		if (boolean != False)
		    result.Key = 0
		else
		    ulong local7 = 0
		    result.Key = local7
		    result. = local7
		endif
        
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean TryGetServantPortraitData(Unity.Entities.Entity entity, ProjectM.Portrait.ServantPortraitData& result)

		ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		System.Int32 local6 = component.GuidHash

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.Portrait.ServantPortraitData>()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Boolean AnyInputFieldFocused()
		ProjectM.UI.ServantInventorySubMenu _Menu = this._Menu

		System.Boolean boolean = _Menu.AnyInputFieldFocused()

		if (boolean != False)
		    return True
		endif
        
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField
		System.Boolean m_AllowInput = nameInputField.m_AllowInput
		return m_AllowInput
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ProjectM.UI.ServantInventorySubMenu _Menu = this._Menu

		System.Boolean boolean = _Menu.AnyInputFieldFocused()

		if (boolean != False)
		else
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup
		    TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField
		    System.Boolean m_AllowInput = nameInputField.m_AllowInput
		endif
        

		if (m_AllowInput == False)
            goto INSN_180C306E3
        endif
		keyFlags.value__ = constant6
		return

		INSN_180C306E3:
		keyFlags.value__ = constant6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list..ctor()
		this._ItemSlotDatas = list
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list2..ctor()
		this._ArmorSlotDatas = list2
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list3..ctor()
		this._GrimoireSlotDatas = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._WeaponSlotDatas = list4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void <OnStartRunning>b__19_0(Unity.Entities.Entity menuEntity, ProjectM.UI.ServantInventorySubMenu menu)

		this.UpdateMenu(menu, menuEntity) //(ServantInventorySubMenu menu, Entity menuEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void <OnStartRunning>b__19_1()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantTypeData>()

		if (boolean != False)
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = this._ChangeNamePopup

		    _ChangeNamePopup.RandomizeServantName()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void <UpdateMenu>b__20_0()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity
		Unity.Entities.Entity _Target = this._Target

		ProjectM.EventHelper.TryMoveAllItems(entityManager, _Target, controlledEntity) //(EntityManager entityManager, Entity fromEntity, Entity toEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantInventorySubMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantInventorySubMenu>()
		local17[0] = componentType2
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant67 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant67' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local26[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_20 = constant75
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local29[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_21 = constant84
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantInventorySubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantInventorySubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


