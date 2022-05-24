Type: AltarstationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.StationBonusEntry bonusEntryPrefab = this.BonusEntryPrefab
		UnityEngine.UI.GridLayoutGroup bonusesParent = this.BonusesParent
		System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> action = new System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__21_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(bonusEntryPrefab, bonusesParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BonusesSelectionGroup = gridSelectionGroup
		ProjectM.UI.RequirementEntry requirementEntryPrefab = this.RequirementEntryPrefab
		UnityEngine.UI.GridLayoutGroup requirementsParent = this.RequirementsParent
		System.Action`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> action2 = new System.Action`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__21_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>()

		gridSelectionGroup2..ctor(requirementEntryPrefab, requirementsParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.RequirementsGridSelectionGroup = gridSelectionGroup2
		AltarstationAbilityEntry abilityEntryPrefab = this.AbilityEntryPrefab
		UnityEngine.UI.GridLayoutGroup abilitiesParent = this.AbilitiesParent
		System.Action`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> action3 = new System.Action`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__21_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data>()

		gridSelectionGroup3..ctor(abilityEntryPrefab, abilitiesParent, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.AbilitiesSelectionGroup = gridSelectionGroup3
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemsParent = this.ItemsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action4 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__21_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(itemEntryPrefab, itemsParent, action4, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.ItemGridSelectionGroup = gridSelectionGroup4
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__21_4 = ProjectM.UI.AltarstationSubMenu/<>c.<>9__21_4

		if (<>9__21_4 == 0)
		    ProjectM.UI.AltarstationSubMenu/<>c <>c = ProjectM.UI.AltarstationSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action5 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action5..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__21_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.AltarstationSubMenu/<>c.<>9 = action5
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> local1 = this.RequirementsGridSelectionGroup

		if (local1 != 0)

		    if ( < 0)
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> local2 = this.AbilitiesSelectionGroup

		    if (local2 == 0)
                goto INSN_18255D78F
            endif
		endif
        
		return True

		INSN_18255D78F:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local3 = this.ItemGridSelectionGroup

		if (local3 != 0)
            goto INSN_18255D7A1
        endif
		return local3

		INSN_18255D7A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__21_0(ProjectM.UI.StationBonusEntry entry, ProjectM.UI.StationBonusEntry/Data data)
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

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__21_1(ProjectM.UI.RequirementEntry entry, ProjectM.UI.RequirementEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.

		ProjectM.UI.RequirementEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__21_2(AltarstationAbilityEntry entry, AltarstationAbilityEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		UnityEngine.UI.Image icon = entry.Icon
		System.String keybind = data.Keybind

		icon.set_sprite()
		LocalizedText keybind2 = entry.Keybind
		System.String keybind3 = data.Keybind

		keybind2.ForceSet(keybind3) //(String text)
		LocalizedText name = entry.Name
		System.String keybind4 = data.Keybind

		name.Set()
		entry.EntryId = local18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__21_3(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


