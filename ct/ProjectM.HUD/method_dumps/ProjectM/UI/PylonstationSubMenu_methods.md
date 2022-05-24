Type: PylonstationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local1 = this.InputInventorySelectionGroup

		if (local1 == 0)
		    return local1
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__95_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup..ctor()
		this.InputInventorySelectionGroup = gridSelectionGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()

		entryGroup..ctor()
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__95_1 = ProjectM.UI.PylonstationSubMenu/<>c.<>9__95_1

		if (<>9__95_1 == 0)
		    ProjectM.UI.PylonstationSubMenu/<>c <>c = ProjectM.UI.PylonstationSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action2 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action2..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__95_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.PylonstationSubMenu/<>c.<>9 = action2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Void SetAllied(System.Boolean value)
		this.isAllied = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Boolean GetAllied()
		System.Boolean isAllied = this.isAllied
		return isAllied



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Void .ctor()
		this.isAllied = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__95_0(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


