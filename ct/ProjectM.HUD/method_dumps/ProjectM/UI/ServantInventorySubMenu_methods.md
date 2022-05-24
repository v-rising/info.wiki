Type: ServantInventorySubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Boolean AnyInputFieldFocused()
		TMPro.TMP_InputField nameServant_InputField = this.NameServant_InputField
		System.Boolean m_AllowInput = nameServant_InputField.m_AllowInput
		return m_AllowInput
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup equipmentItemsParent = this.EquipmentItemsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__70_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(itemEntryPrefab, equipmentItemsParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InventorySelectionGroup = gridSelectionGroup
		UnityEngine.UI.GridLayoutGroup armorParent = this.ArmorParent
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(armorParent, local9) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.UI.GridLayoutGroup armorParent2 = this.ArmorParent
		    ItemGridSelectionEntry itemEntryPrefab2 = this.ItemEntryPrefab
		    System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		    action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__70_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Collections.Generic.List`1<ItemGridSelectionEntry> preInstantiatedEquipmentEntries = this.PreInstantiatedEquipmentEntries
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		    gridSelectionGroup2..ctor(itemEntryPrefab2, armorParent2, action2, local5, local5, preInstantiatedEquipmentEntries) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		    this.ArmorSelectionGroup = gridSelectionGroup2
		endif
        
		UnityEngine.UI.GridLayoutGroup grimoireParent = this.GrimoireParent
		ulong local19 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(grimoireParent, local19) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1830BC3AD
        endif
		ItemGridSelectionEntry itemEntryPrefab3 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup grimoireParent2 = this.GrimoireParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action3 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__70_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(itemEntryPrefab3, grimoireParent2, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.GrimoireSelectionGroup = gridSelectionGroup3

		INSN_1830BC3AD:
		UnityEngine.UI.GridLayoutGroup weaponParent = this.WeaponParent
		ulong local28 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(weaponParent, local28) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1830BC46A
        endif
		ItemGridSelectionEntry itemEntryPrefab4 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup weaponParent2 = this.WeaponParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action4 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__70_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(itemEntryPrefab4, weaponParent2, action4, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.WeaponSelectionGroup = gridSelectionGroup4

		INSN_1830BC46A:
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int64 local39 = 0xFFFFFFFF

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, local39, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__70_4 = ProjectM.UI.ServantInventorySubMenu/<>c.<>9__70_4

		if (<>9__70_4 != 0)
            goto INSN_1830BC57B
        endif
		ProjectM.UI.ServantInventorySubMenu/<>c <>c = ProjectM.UI.ServantInventorySubMenu/<>c.<>9
		System.Action`2<InputContextEntry,InputContextEntry/Data> action5 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		action5..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__70_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.ServantInventorySubMenu/<>c.<>9 = action5

		INSN_1830BC57B:
		ProjectM.UI.ServantInventorySubMenu/<>c.<>9 = action5
		System.Int32 88 = 88
		this._Settings = 0
		this._Settings.TransferItemFlag = 0
		this._Settings.RepairItemFlag = 0
		this._Settings.UnEquipItemFlag = 0
		this._Settings.GetLocalInventoryEntity = local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void StartRunning()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		armorSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		grimoireSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = this.WeaponSelectionGroup

		weaponSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup2 = this.InventorySelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup2 = this.ArmorSelectionGroup
		inventorySelectionGroup2. = armorSelectionGroup2
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup3 = this.ArmorSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup3 = this.InventorySelectionGroup
		armorSelectionGroup3. = inventorySelectionGroup3
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup4 = this.ArmorSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup2 = this.GrimoireSelectionGroup
		armorSelectionGroup4. = grimoireSelectionGroup2
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup2 = this.WeaponSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup3 = this.GrimoireSelectionGroup
		weaponSelectionGroup2. = grimoireSelectionGroup3
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup4 = this.GrimoireSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup5 = this.ArmorSelectionGroup
		grimoireSelectionGroup4. = armorSelectionGroup5
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup5 = this.GrimoireSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup3 = this.WeaponSelectionGroup
		grimoireSelectionGroup5. = weaponSelectionGroup3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	ProjectM.UI.ServantInventorySubMenu/MenuSettings GetDefaultSettings()
		System.Int32 88 = 88
		this. = 0
		this.m_CachedPtr = 0
		this._Rect = 0
		this.OnDisabled = 0
		this.OpenSound = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	ProjectM.UI.ServantInventorySubMenu/MenuSettings get_Settings()
		this. = 
		this.m_CachedPtr = 
		this._Rect = 
		this.OnDisabled = 
		this.OpenSound = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void InitSettings(System.Nullable`1<ProjectM.InputFlag> useItemFlag, System.Nullable`1<ProjectM.InputFlag> transferItemFlag, System.Nullable`1<ProjectM.InputFlag> splitItemFlag, System.Nullable`1<ProjectM.InputFlag> repairItemFlag, System.Nullable`1<ProjectM.InputFlag> dropItemFlag, System.Nullable`1<ProjectM.InputFlag> unEquipItemFlag, System.Nullable`1<System.Boolean> initStandardDrag, System.Func`1<Unity.Entities.Entity> getLocalUser, System.Func`1<Unity.Entities.Entity> getLocalInventory, System.Func`1<Unity.Entities.Entity> getRemoteInventory)
		this._Settings = 1

		if ( != 0)

		    ProjectM.InputFlag value = useItemFlag.Value
		    this._Settings.UseItemFlag = value
		endif
        

		if ( == 0)
            goto INSN_1830BB24F
        endif

		ProjectM.InputFlag value2 = transferItemFlag.Value
		this._Settings.TransferItemFlag = value2

		INSN_1830BB24F:

		if ( == 0)
            goto INSN_1830BB26B
        endif

		ProjectM.InputFlag value3 = splitItemFlag.Value
		this._Settings.SplitItemFlag = value3

		INSN_1830BB26B:

		ProjectM.InputFlag value4 = .Value
		this._Settings.RepairItemFlag = value4

		ProjectM.InputFlag value5 = .Value
		this._Settings.DropItemFlag = value5

		ProjectM.InputFlag value6 = .Value
		this._Settings.UnEquipItemFlag = value6

		if ( == 0)
            goto INSN_1830BB2E3
        endif

		System.Boolean value7 = .Value
		this._Settings.InitStandardDrag = value7

		INSN_1830BB2E3:

		if (constant28 == 0)
            goto INSN_1830BB2FC
        endif
		this._Settings.GetLocalUserEntity = 0

		INSN_1830BB2FC:

		if (constant31 == 0)
            goto INSN_1830BB315
        endif
		this._Settings.GetLocalInventoryEntity = 0

		INSN_1830BB315:

		if (constant34 == 0)
            goto INSN_1830BB331
        endif
		this._Settings.GetRemoteInventoryEntity = 0

		INSN_1830BB331:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void InitSettings(System.Nullable`1<System.Boolean> enableUseItems, System.Nullable`1<System.Boolean> enableSplitItems, System.Nullable`1<System.Boolean> enableRepairItems, System.Nullable`1<System.Boolean> enableDropItems, System.Nullable`1<System.Boolean> enableUnEquipItems, System.Nullable`1<System.Boolean> enableStartCraft, System.Nullable`1<System.Boolean> enableCancelCraft, System.Nullable`1<System.Boolean> enableDragInventory, System.Nullable`1<System.Boolean> enableDragEquipment, System.Nullable`1<Unity.Entities.Entity> localInventoryEntity, System.Nullable`1<Unity.Entities.Entity> remoteInventoryEntity, System.Func`1<Unity.Entities.Entity> getLocalUser)

		if ( != 0)

		    System.Boolean value = .Value
		    this._Settings.UseItemFlag = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void OnUpdateFromParent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayerEntity, Unity.Entities.Entity localUserEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventoryLocalizationKeys localizationKeys)
		ulong local8 = 0
		System.Int32 96 = 96
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache = this._InventoryContextEntriesCache

		_InventoryContextEntriesCache.Clear()
		UnityEngine.Transform tooltipAnchor_Gear = this.TooltipAnchor_Gear

		UnityEngine.Vector3 position = .position
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup
		System.Single single = position.z

		System.Boolean boolean = inventorySelectionGroup.TryGetHoveredEntry(local8) //(T& entry)

		if (boolean != False)
		      = local8.

		    System.Boolean boolean2 = inventorySelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ulong local20 = 0
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( != local20)

		            System.Boolean boolean3 = .HasComponent<ProjectM.Consumable>()

		            if (boolean3 == False)

		                System.Boolean boolean4 = .HasComponent<ProjectM.Equippable>()

		                if (boolean4 == False)
                            goto INSN_1830BB8C9
                        endif

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		                if (boolean5 == False)
                            goto INSN_1830BB8C9
                        endif
		                  = local8.

		                System.Boolean isEquipped = .IsEquipped(local8) //(Entity itemEntity)

		                if (isEquipped == False)
                            goto INSN_1830BB8C9
                        endif
		            else
		            endif
                    
		            ProjectM.InputFlag useItemFlag = this._Settings.UseItemFlag

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ProjectM.InputFlag useItemFlag2 = this._Settings.UseItemFlag

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.InputFlag dropItemFlag = this._Settings.DropItemFlag

		        if (dropItemFlag == constant47)
                    goto INSN_1830BB944
                endif

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        INSN_1830BB944:
		          = local8.

		        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		        if (boolean6 == False)
                    goto INSN_1830BBB49
                endif

		        if (dropItemFlag == boolean6)
                    goto INSN_1830BBB49
                endif

		        System.Boolean boolean7 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		        if (boolean7 == False)
                    goto INSN_1830BBB49
                endif
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean7 == False)
                    goto INSN_1830BBA14
                endif

		        TValue item = local20.Item

		        INSN_1830BBA14:

		        if ( == local8)
                    goto INSN_1830BBB49
                endif
		          = local8.
		        ulong local38 = 0

		        [instruction error - managed method being called is null]

		        System.Boolean boolean8 = ProjectM.UI.GameplayHelper.AffordToRepair()

		        if (boolean8 == False)
                    goto INSN_1830BBA85
                endif

		        UnityEngine.Color white = UnityEngine.Color.white

		        INSN_1830BBA85:

		        UnityEngine.Color red = UnityEngine.Color.red
		        ulong local44 = 0
		          = local8.

		        ..ctor()

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.InputFlag splitItemFlag = this._Settings.SplitItemFlag

		        if (splitItemFlag == constant71)
                    goto INSN_1830BBB49
                endif
		          = local8.

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        INSN_1830BBB49:

		        if ( == local8)
                    goto INSN_1830BBBC4
                endif
		        System.Func`1<Unity.Entities.Entity> getRemoteInventoryEntity = this._Settings.GetRemoteInventoryEntity

		        Unity.Entities.Entity entity = getRemoteInventoryEntity.Invoke()
		        ulong local50 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (entity == 0)
                    goto INSN_1830BBBC4
                endif
		          = local8.
		        ProjectM.InputFlag transferItemFlag = this._Settings.TransferItemFlag

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        INSN_1830BBBC4:
		          = local8.
		          = local8.

		        Unity.Entities.Entity item2 = transferItemFlag.Item
		          = local8.
		        ulong local55 = 0

		        ..ctor(local8) //(T value)

		        ProjectM.RecipeData item3 = .get_Item()
		    else
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		    System.Boolean boolean9 = armorSelectionGroup.TryGetHoveredEntry(local8) //(T& entry)

		    if (boolean9 == False)
                goto INSN_1830BBD30
            endif
		      = local8.

		    System.Boolean boolean10 = armorSelectionGroup.TryGetValue()

		    if (boolean10 == False)
                goto INSN_1830BBD30
            endif

		    System.Boolean boolean11 = this.AddContexAndTooltipToEquippedSlot()

		    INSN_1830BBD30:
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		    System.Boolean boolean12 = grimoireSelectionGroup.TryGetHoveredEntry(local8) //(T& entry)

		    if (boolean12 == False)
                goto INSN_1830BBDED
            endif
		      = local8.

		    System.Boolean boolean13 = grimoireSelectionGroup.TryGetValue()

		    if (boolean13 == False)
                goto INSN_1830BBDED
            endif

		    System.Boolean boolean14 = this.AddContexAndTooltipToEquippedSlot()

		    INSN_1830BBDED:
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = this.WeaponSelectionGroup

		    System.Boolean boolean15 = weaponSelectionGroup.TryGetHoveredEntry(local8) //(T& entry)

		    if (boolean15 == False)
                goto INSN_1830BBEA3
            endif
		      = local8.

		    System.Boolean boolean16 = weaponSelectionGroup.TryGetValue()

		    if (boolean16 == False)
                goto INSN_1830BBEA3
            endif

		    System.Boolean boolean17 = this.AddContexAndTooltipToEquippedSlot()

		    INSN_1830BBEA3:
		    ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		    System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache2 = this._InventoryContextEntriesCache

		    entryGroup.RefreshEntries(_InventoryContextEntriesCache2) //(List`1 entryData)
		    UnityEngine.RectTransform inventoryShared = this.InventoryShared

		    [instruction error - managed method being called is null]
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	ProjectM.ManagedMissionInjureDataAsset GetInjury()
		ProjectM.ManagedMissionInjureDataAsset _ManagedMissionInjureDataAsset = this._ManagedMissionInjureDataAsset
		return _ManagedMissionInjureDataAsset



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Boolean AddContexAndTooltipToEquippedSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayerEntity, Unity.Entities.Entity localUserEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventoryLocalizationKeys localizationKeys, UnityEngine.Vector3 gearTooltipPos, ItemGridSelectionEntry hoveredItem)
		ulong local10 = 0
		System.Int32 2 = 2

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		ProjectM.UI.InputContextsCollection.AddActionToCache()
		ProjectM.InputFlag dropItemFlag = this._Settings.DropItemFlag

		if (dropItemFlag != constant10)

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		endif
        
		ProjectM.UI.FakeTooltip fakeTooltip = this.FakeTooltip

		dropItemFlag..ctor(localPlayerEntity) //(T value)

		dropItemFlag..ctor(localPlayerEntity) //(T value)
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		  = local18.

		System.Boolean boolean = fakeTooltip.SetTooltip()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void HandleInput(Unity.Entities.EntityManager entityManager, ProjectM.InputState inputState, Unity.Entities.EntityQuery getItemDataQuery, ProjectM.GameDataSystem gameDataSystem)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 96 = 96
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local7 = this.InventorySelectionGroup
		ulong local8 = 0
		ProjectM.InputFlag local9 = inputState.InputsDown
		ProjectM.InputFlag local11 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local12 = inputState.InputsPressedInThisContext
		System.Single local13 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local14 = inputState.MouseWorldPositionPlayerPlane
		System.Single local15 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local7.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local16 = this.ArmorSelectionGroup
		ProjectM.InputFlag local17 = inputState.InputsDown
		ProjectM.InputFlag local19 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local20 = inputState.InputsPressedInThisContext
		System.Single local21 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local22 = inputState.MouseWorldPositionPlayerPlane
		System.Single local23 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local16.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local24 = this.GrimoireSelectionGroup
		ProjectM.InputFlag local25 = inputState.InputsDown
		ProjectM.InputFlag local27 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local28 = inputState.InputsPressedInThisContext
		System.Single local29 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local30 = inputState.MouseWorldPositionPlayerPlane
		System.Single local31 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local24.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local32 = this.WeaponSelectionGroup
		ProjectM.InputFlag local33 = inputState.InputsDown
		ProjectM.InputFlag local35 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local36 = inputState.InputsPressedInThisContext
		System.Single local37 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local38 = inputState.MouseWorldPositionPlayerPlane
		System.Single local39 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local32.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local40 = this.InventorySelectionGroup
		System.Func`1<Unity.Entities.Entity> local41 = this._Settings.GetLocalInventoryEntity
		System.Func`1<Unity.Entities.Entity> local42 = this._Settings.GetRemoteInventoryEntity

		if ( != local5)
		    ProjectM.InputFlag local43 = this._Settings.UseItemFlag
		    ulong local44 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Boolean IsHovered()
		ProjectM.UI.BlockerArea inputBlocker = this.InputBlocker
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(inputBlocker, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BlockerArea inputBlocker2 = this.InputBlocker

		    if (inputBlocker2._Hovered != False)
		        return True
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		    if (inventorySelectionGroup == 0)
                goto INSN_1830BB4E8
            endif

		    System.Boolean boolean2 = inventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean2 == False)

		        INSN_1830BB4E8:
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		        if (armorSelectionGroup == 0)
                    goto INSN_1830BB509
                endif

		        System.Boolean boolean3 = armorSelectionGroup.TryGetHoveredEntry()

		        if (boolean3 == False)

		            INSN_1830BB509:
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		            if (grimoireSelectionGroup == 0)
                        goto INSN_1830BB52E
                    endif

		            System.Boolean boolean4 = grimoireSelectionGroup.TryGetHoveredEntry()

		            if (boolean4 == False)

		                INSN_1830BB52E:
		                ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = this.WeaponSelectionGroup

		                if (weaponSelectionGroup == 0)
                            goto INSN_1830BB553
                        endif

		                System.Boolean boolean5 = weaponSelectionGroup.TryGetHoveredEntry()

		                if (boolean5 == False)

		                    INSN_1830BB553:
		                    ulong local15 = 0
		                    return local15
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Boolean IsAnySlotHovered()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		if (inventorySelectionGroup != 0)

		    System.Boolean boolean = inventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean != False)
                goto INSN_1830BB402
            endif
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		if (armorSelectionGroup == 0)
            goto INSN_1830BB3C0
        endif

		System.Boolean boolean2 = armorSelectionGroup.TryGetHoveredEntry()

		if (boolean2 != False)
            goto INSN_1830BB402
        endif

		INSN_1830BB3C0:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		if (grimoireSelectionGroup == 0)
            goto INSN_1830BB3E1
        endif

		System.Boolean boolean3 = grimoireSelectionGroup.TryGetHoveredEntry()

		if (boolean3 != False)
            goto INSN_1830BB402
        endif

		INSN_1830BB3E1:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = this.WeaponSelectionGroup

		if (weaponSelectionGroup == 0)
            goto INSN_1830BB40A
        endif

		System.Boolean boolean4 = weaponSelectionGroup.TryGetHoveredEntry()

		if (boolean4 == False)
            goto INSN_1830BB40A
        endif

		INSN_1830BB402:
		return True

		INSN_1830BB40A:
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void SetStoredInjury(ProjectM.ManagedMissionInjureDataAsset injury)
		this._ManagedMissionInjureDataAsset = injury



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void .ctor()
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._InventoryContextEntriesCache = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__70_0(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.PrefabGUID entryId = data.EntryId
		UnityEngine.Sprite itemSprite = data.ItemSprite
		UpgradeStatus upgradeStatus = data.UpgradeStatus
		System.Boolean isEmpty = data.IsEmpty
		System.Boolean has_value = data.BloodPotionInfo.has_value
		  = data.

		ItemGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__70_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.PrefabGUID entryId = data.EntryId
		UnityEngine.Sprite itemSprite = data.ItemSprite
		UpgradeStatus upgradeStatus = data.UpgradeStatus
		System.Boolean isEmpty = data.IsEmpty
		System.Boolean has_value = data.BloodPotionInfo.has_value
		  = data.

		ItemGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__70_2(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.PrefabGUID entryId = data.EntryId
		UnityEngine.Sprite itemSprite = data.ItemSprite
		UpgradeStatus upgradeStatus = data.UpgradeStatus
		System.Boolean isEmpty = data.IsEmpty
		System.Boolean has_value = data.BloodPotionInfo.has_value
		  = data.

		ItemGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__70_3(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.PrefabGUID entryId = data.EntryId
		UnityEngine.Sprite itemSprite = data.ItemSprite
		UpgradeStatus upgradeStatus = data.UpgradeStatus
		System.Boolean isEmpty = data.IsEmpty
		System.Boolean has_value = data.BloodPotionInfo.has_value
		  = data.

		ItemGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()


