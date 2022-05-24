Type: SalvagestationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local1 = this.InputInventorySelectionGroup

		if (local1 != 0)
		    return True
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local2 = this.OutputInventorySelectionGroup

		if (local2 != 0)
            goto INSN_1827507B4
        endif
		return local2

		INSN_1827507B4:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.StationBonusEntry bonusEntryPrefab = this.BonusEntryPrefab
		UnityEngine.UI.GridLayoutGroup bonusesParent = this.BonusesParent
		System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> action = new System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__38_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(bonusEntryPrefab, bonusesParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BonusesSelectionGroup = gridSelectionGroup
		ItemGridSelectionEntry itemInputEntryPrefab = this.ItemInputEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemInputsParent = this.ItemInputsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__38_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup2..ctor(itemInputEntryPrefab, itemInputsParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InputInventorySelectionGroup = gridSelectionGroup2
		ItemGridSelectionEntry itemOutputEntryPrefab = this.ItemOutputEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemOutputsParent = this.ItemOutputsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action3 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__38_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(itemOutputEntryPrefab, itemOutputsParent, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.OutputInventorySelectionGroup = gridSelectionGroup3
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__38_3 = ProjectM.UI.SalvagestationSubMenu/<>c.<>9__38_3

		if (<>9__38_3 == 0)
		    ProjectM.UI.SalvagestationSubMenu/<>c <>c = ProjectM.UI.SalvagestationSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action4 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action4..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__38_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.SalvagestationSubMenu/<>c.<>9 = action4
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = this.InputInventorySelectionGroup
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		inputInventorySelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = this.OutputInventorySelectionGroup
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		System.Single single3 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		outputInventorySelectionGroup.HandleInput()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__38_0(ProjectM.UI.StationBonusEntry entry, ProjectM.UI.StationBonusEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		UnityEngine.Sprite sprite_Locked = data.Sprite_Locked
		StunLocalization.LocalizationKey bonusKey = data.BonusKey
		StunLocalization.LocalizationKey textRequirements = data.TextRequirements
		StunLocalization.LocalizationKey textBonus = data.TextBonus
		System.Nullable`1<StunLocalization.LocalizationKey> floorType = data.FloorType
		  = data.
		UnityEngine.Sprite sprite_Locked_ImageText = data.Sprite_Locked_ImageText

		ProjectM.UI.StationBonusEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__38_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.SalvagestationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__38_2(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


