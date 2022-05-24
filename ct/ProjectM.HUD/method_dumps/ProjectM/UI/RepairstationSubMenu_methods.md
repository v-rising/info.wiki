Type: RepairstationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.RequirementEntry requirementEntryPrefab = this.RequirementEntryPrefab
		UnityEngine.UI.GridLayoutGroup requirementsParent = this.RequirementsParent
		System.Action`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> action = new System.Action`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(requirementEntryPrefab, requirementsParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.RequirementsGridSelectionGroup = gridSelectionGroup
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemsParent = this.ItemsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__13_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup2..ctor(itemEntryPrefab, itemsParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.ItemGridSelectionGroup = gridSelectionGroup2
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__13_2 = ProjectM.UI.RepairstationSubMenu/<>c.<>9__13_2

		if (<>9__13_2 == 0)
		    ProjectM.UI.RepairstationSubMenu/<>c <>c = ProjectM.UI.RepairstationSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action3 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action3..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__13_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.RepairstationSubMenu/<>c.<>9 = action3
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> local1 = this.RequirementsGridSelectionGroup

		if (local1 != 0)
		    return True
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local2 = this.ItemGridSelectionGroup

		if (local2 != 0)
            goto INSN_18273DDD0
        endif
		return local2

		INSN_18273DDD0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__13_0(ProjectM.UI.RequirementEntry entry, ProjectM.UI.RequirementEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.

		ProjectM.UI.RequirementEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__13_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


