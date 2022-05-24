Type: UnitSpawnerstationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.StationBonusEntry bonusEntryPrefab = this.BonusEntryPrefab
		UnityEngine.UI.GridLayoutGroup bonusesParent = this.BonusesParent
		System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> action = new System.Action`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__26_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(bonusEntryPrefab, bonusesParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BonusesSelectionGroup = gridSelectionGroup
		RefinementstationRecipeEntry recipeEntryPrefab = this.RecipeEntryPrefab
		UnityEngine.UI.GridLayoutGroup recipesParent = this.RecipesParent
		System.Action`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> action2 = new System.Action`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__26_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data>()

		gridSelectionGroup2..ctor(recipeEntryPrefab, recipesParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.RecipesSelectionGroup = gridSelectionGroup2
		ItemGridSelectionEntry itemInputEntryPrefab = this.ItemInputEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemInputsParent = this.ItemInputsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action3 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__26_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(itemInputEntryPrefab, itemInputsParent, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InputInventorySelectionGroup = gridSelectionGroup3
		ItemGridSelectionEntry itemOutputEntryPrefab = this.ItemOutputEntryPrefab
		UnityEngine.UI.GridLayoutGroup itemOutputsParent = this.ItemOutputsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action4 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__26_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(itemOutputEntryPrefab, itemOutputsParent, action4, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.OutputInventorySelectionGroup = gridSelectionGroup4
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__26_4 = ProjectM.UI.UnitSpawnerstationSubMenu/<>c.<>9__26_4

		if (<>9__26_4 == 0)
		    ProjectM.UI.UnitSpawnerstationSubMenu/<>c <>c = ProjectM.UI.UnitSpawnerstationSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action5 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action5..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__26_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.UnitSpawnerstationSubMenu/<>c.<>9 = action5
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> local1 = this.RecipesSelectionGroup

		if (local1 != 0)

		    if ( < 0)
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local2 = this.InputInventorySelectionGroup

		    if (local2 == 0)
                goto INSN_180FD27A3
            endif
		endif
        
		return True

		INSN_180FD27A3:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local3 = this.OutputInventorySelectionGroup

		if (local3 != 0)
            goto INSN_180FD27B5
        endif
		return local3

		INSN_180FD27B5:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup = this.RecipesSelectionGroup
		ulong local3 = 0
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		recipesSelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup2 = this.RecipesSelectionGroup
		  = recipesSelectionGroup2.

		System.Boolean boolean = recipesSelectionGroup2.TryGetEntry(local3, local3) //(Int32 index, T& entry)

		if (boolean != False)
		    ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		    System.Single single3 = inputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		    System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = inputState.
		      = inputState.

		    local3.HandleInput()
		endif
        
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup3 = this.RecipesSelectionGroup
		local3 += 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Boolean TryGetHoveredRecipeEntryItem(RefinementstationRecipeEntry& hoveredRecipeEntry, ProjectM.PrefabGUID& hoveredItemGuid)
		ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup = this.RecipesSelectionGroup
		ulong local4 = 0
		ulong local5 = 0
		  = recipesSelectionGroup.

		if (local5 < )

		    System.Boolean boolean = recipesSelectionGroup.TryGetEntry()

		    if (boolean != False)

		        System.Boolean boolean2 = local6.TryGetHoveredItem()

		        if (boolean2 != False)
                    goto INSN_180FD2D4B
                endif
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup2 = this.RecipesSelectionGroup
		    local4 += 1

		    INSN_180FD2D4B:
		    hoveredRecipeEntry. = local6
		    hoveredItemGuid.GuidHash = local7
		    return True
		endif
        
		ulong local13 = 0

		[instruction error - managed method being called is null]
		hoveredItemGuid.GuidHash = recipesSelectionGroup
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__26_0(ProjectM.UI.StationBonusEntry entry, ProjectM.UI.StationBonusEntry/Data data)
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__26_1(RefinementstationRecipeEntry entry, RefinementstationRecipeEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.ControllerType ControllerType = inputSystem.<ControllerType>k__BackingField
		System.Int32 local7 = ControllerType.value__
		System.Int32 m_InternalCapacity = data.Requirements.m_InternalCapacity
		System.Int32 m_InternalCapacity2 = data.OutputItems.m_InternalCapacity

		RefinementstationRecipeEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__26_2(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__26_3(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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


