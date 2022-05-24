Type: EquipmentSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup armorParent = this.ArmorParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(itemEntryPrefab, armorParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.ArmorSelectionGroup = gridSelectionGroup
		ItemGridSelectionEntry itemEntryPrefab2 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup weaponParent = this.WeaponParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup2..ctor(itemEntryPrefab2, weaponParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.WeaponSelectionGroup = gridSelectionGroup2
		ItemGridSelectionEntry itemEntryPrefab3 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup cloakParent = this.CloakParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action3 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(itemEntryPrefab3, cloakParent, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.CloakSelectionGroup = gridSelectionGroup3
		ItemGridSelectionEntry itemEntryPrefab4 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup headParent = this.HeadParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action4 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__17_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(itemEntryPrefab4, headParent, action4, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.HeadSelectionGroup = gridSelectionGroup4
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__17_4 = ProjectM.UI.EquipmentSubMenu/<>c.<>9__17_4

		if (<>9__17_4 == 0)
		    ProjectM.UI.EquipmentSubMenu/<>c <>c = ProjectM.UI.EquipmentSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action5 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action5..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__17_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.EquipmentSubMenu/<>c.<>9 = action5
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__17_0(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__17_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__17_2(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.EquipmentSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__17_3(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


