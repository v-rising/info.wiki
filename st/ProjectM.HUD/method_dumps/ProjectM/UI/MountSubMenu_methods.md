Type: MountSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup containerParent = this.ContainerParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__32_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(itemEntryPrefab, containerParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InventorySelectionGroup = gridSelectionGroup
		ItemGridSelectionEntry itemEntryPrefab2 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup feedContainerParent = this.FeedContainerParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__32_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup2..ctor(itemEntryPrefab2, feedContainerParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.FeedInventorySelectionGroup = gridSelectionGroup2
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__32_2 = ProjectM.UI.MountSubMenu/<>c.<>9__32_2

		if (<>9__32_2 == 0)
		    ProjectM.UI.MountSubMenu/<>c <>c = ProjectM.UI.MountSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action3 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action3..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__32_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.MountSubMenu/<>c.<>9 = action3
		endif
        
		this._Settings = 0
		this._Settings.DropItemFlag = 0
		this._Settings.GetRemoteInventoryEntity = local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	ProjectM.UI.MountSubMenu/MenuSettings GetDefaultSettings()
		this. = 0
		this.m_CachedPtr = 0
		this._Rect = local5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	ProjectM.UI.MountSubMenu/MenuSettings get_Settings()
		this. = 
		this.m_CachedPtr = 
		this._Rect = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void InitStandardWorkstationSettings()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void InitSettings(System.Nullable`1<ProjectM.InputFlag> transferItemFlag, System.Nullable`1<ProjectM.InputFlag> splitItemFlag, System.Func`1<Unity.Entities.Entity> getLocalInventory, System.Func`1<Unity.Entities.Entity> getRemoteInventory, System.Func`1<Unity.Entities.Entity> getFeedInventory)

		if ( != 0)

		    ProjectM.InputFlag value = transferItemFlag.Value
		    this._Settings = value
		endif
        

		if ( == 0)
            goto INSN_18082C340
        endif

		ProjectM.InputFlag value2 = splitItemFlag.Value
		this._Settings.SplitItemFlag = value2

		INSN_18082C340:

		if (getLocalInventory == 0)
            goto INSN_18082C357
        endif
		this._Settings.GetLocalInventoryEntity = getLocalInventory

		INSN_18082C357:

		if (constant11 == 0)
            goto INSN_18082C370
        endif
		this._Settings.GetRemoteInventoryEntity = 0

		INSN_18082C370:

		if (constant14 == 0)
            goto INSN_18082C389
        endif
		this._Settings.GetFeedInventoryEntity = 0

		INSN_18082C389:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void OnUpdateFromParent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayerEntity, Unity.Entities.Entity localUserEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventoryLocalizationKeys localizationKeys)
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache = this._InventoryContextEntriesCache
		ulong local9 = 0

		_InventoryContextEntriesCache.Clear()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup
		ulong local11 = 0

		System.Boolean boolean = inventorySelectionGroup.TryGetHoveredEntry(local9) //(T& entry)

		if (boolean == False)
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> feedInventorySelectionGroup = this.FeedInventorySelectionGroup

		    System.Boolean boolean2 = feedInventorySelectionGroup.TryGetHoveredEntry(local9) //(T& entry)

		    if (boolean2 == False)
                goto INSN_18082CACD
            endif
		endif
        
		  = local9.

		System.Boolean boolean3 = inventorySelectionGroup.TryGetValue()

		if (boolean3 == False)
            goto INSN_18082CACD
        endif
		System.Int32 2 = 2
		  = local11.

		ProjectM.UI.InputContextsCollection.AddActionToCache()
		ProjectM.InputFlag dropItemFlag = this._Settings.DropItemFlag

		if (dropItemFlag == constant29)
            goto INSN_18082C735
        endif
		  = local11.

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_18082C735:

		if ( <= 1)
            goto INSN_18082C79F
        endif
		ProjectM.InputFlag splitItemFlag = this._Settings.SplitItemFlag

		if (splitItemFlag == constant32)
            goto INSN_18082C79F
        endif
		  = local11.

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_18082C79F:
		ProjectM.UI.MountSubMenu/MenuSettings _Settings = this._Settings

		if (_Settings == 0)
            goto INSN_18082C7E1
        endif
		  = local11.

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_18082C7E1:
		  = _Settings.
		  = local9.

		Unity.Entities.Entity item = _Settings.Item

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Salvageable>()

		if (boolean4 != False)
            goto INSN_18082C840
        endif

		INSN_18082C840:
		ulong local27 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean4 == False)
            goto INSN_18082C861
        endif

		INSN_18082C861:

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer = local11.GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length = local11.Length
		System.Boolean local31 = length > 0
		  = local9.

		local11..ctor(local9) //(T value)

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer2 = local11.GetBuffer<ProjectM.RecipeRequirementBuffer>()
		UnityEngine.Transform tooltipAnchor_Inventory = this.TooltipAnchor_Inventory
		ProjectM.UI.FakeTooltip fakeTooltip = this.FakeTooltip
		  = buffer2.

		UnityEngine.Vector3 position = local11.position
		  = local9.

		local11..ctor(localPlayerEntity) //(T value)
		  = local9.

		local11..ctor(local9) //(T value)
		ulong local41 = 0

		local11..ctor(localUserEntity) //(T value)

		System.Boolean boolean5 = fakeTooltip.SetTooltip()

		INSN_18082CACD:
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache2 = this._InventoryContextEntriesCache

		entryGroup.RefreshEntries(_InventoryContextEntriesCache2) //(List`1 entryData)

		if (boolean5 != False)
            goto INSN_18082CB0C
        endif
		ProjectM.UI.FakeTooltip fakeTooltip2 = this.FakeTooltip

		fakeTooltip2.DisableTooltip()

		INSN_18082CB0C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void HandleInput(Unity.Entities.EntityManager entityManager, ProjectM.InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup
		  = inputState.
		  = inputState.

		inventorySelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> feedInventorySelectionGroup = this.FeedInventorySelectionGroup
		  = inputState.
		  = inputState.

		feedInventorySelectionGroup.HandleInput()
		System.Func`1<Unity.Entities.Entity> getLocalInventoryEntity = this._Settings.GetLocalInventoryEntity

		Unity.Entities.Entity entity = getLocalInventoryEntity.Invoke()
		  = inputState.
		  = inputState.

		this.HandleInventoryInput()
		System.Func`1<Unity.Entities.Entity> getFeedInventoryEntity = this._Settings.GetFeedInventoryEntity

		Unity.Entities.Entity entity2 = getFeedInventoryEntity.Invoke()
		  = inputState.
		  = inputState.

		this.HandleInventoryInput()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void HandleInventoryInput(Unity.Entities.Entity inventory, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, ProjectM.InputState inputState, Unity.Entities.EntityManager entityManager)

		if ( != 0)
		    ProjectM.UI.MountSubMenu/MenuSettings local7 = this._Settings
		    ulong local8 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void _OnDisabled()
		UnityEngine.RectTransform tagEditPopupNode = this.TagEditPopupNode
		ulong local3 = 0

		StunShared.UI.UIHelper.SetActive(tagEditPopupNode, local3) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.BlockerArea inputBlocker = this.InputBlocker
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(inputBlocker, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BlockerArea inputBlocker2 = this.InputBlocker

		    if (inputBlocker2._Hovered != False)
                goto INSN_18082C4B7
            endif
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		if (inventorySelectionGroup == 0)
            goto INSN_18082C4C4
        endif

		System.Boolean boolean2 = inventorySelectionGroup.TryGetHoveredEntry()

		if (boolean2 == False)
            goto INSN_18082C4C4
        endif

		INSN_18082C4B7:
		return True

		INSN_18082C4C4:
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Boolean IsAnySlotHovered()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		if (inventorySelectionGroup != 0)

		    System.Boolean boolean = inventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean != False)
		        return True
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Boolean IsAnyButtonHovered()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void .ctor()
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._InventoryContextEntriesCache = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__32_0(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.MountSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__32_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


