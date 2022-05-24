Type: InventorySubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Int32 get_CurrentTab()
		System.Int32 CurrentTab = this.<CurrentTab>k__BackingField
		return CurrentTab



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void set_CurrentTab(System.Int32 value)
		this.<CurrentTab>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void _ResetInAnimation()
		ulong local1 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		StunShared.UI.Motion2DInOut openMotions = this.OpenMotions
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(openMotions, local5) //(Object x, Object y)

		if (boolean != False)
		    StunShared.UI.Motion2DInOut openMotions2 = this.OpenMotions
		    ulong local9 = 0

		    StunShared.UI.Evaluateable/State state = openMotions2.Evaluate(local9) //(Boolean show)
		endif
        
		StunShared.UI.Motion2DInOut openMotions3 = this.OpenMotions
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(openMotions3, local13) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1823FE11E
        endif
		StunShared.UI.Motion2DInOut openMotions4 = this.OpenMotions
		ulong local17 = 0
		System.Int32 1 = 1

		openMotions4.Evaluate(1, local17) //(Direction direction, Single t)

		INSN_1823FE11E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void _OnDisabled()
		ulong local1 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		this._SalvageList = list
		ItemGridSelectionEntry itemEntryPrefab = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup equipmentItemsParent = this.EquipmentItemsParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(itemEntryPrefab, equipmentItemsParent, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InventorySelectionGroup = gridSelectionGroup
		UnityEngine.UI.GridLayoutGroup armorParent = this.ArmorParent
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(armorParent, local10) //(Object x, Object y)

		if (boolean != False)
		    ItemGridSelectionEntry itemEntryPrefab2 = this.ItemEntryPrefab
		    UnityEngine.UI.GridLayoutGroup armorParent2 = this.ArmorParent
		    System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action2 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		    action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Collections.Generic.List`1<ItemGridSelectionEntry> preInstantiatedEquipmentEntries = this.PreInstantiatedEquipmentEntries
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		    gridSelectionGroup2..ctor(itemEntryPrefab2, armorParent2, action2, local6, local6, preInstantiatedEquipmentEntries) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		    this.ArmorSelectionGroup = gridSelectionGroup2
		endif
        
		UnityEngine.UI.GridLayoutGroup grimoireParent = this.GrimoireParent
		ulong local20 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(grimoireParent, local20) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1823FD4F8
        endif
		ItemGridSelectionEntry itemEntryPrefab3 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup grimoireParent2 = this.GrimoireParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action3 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(itemEntryPrefab3, grimoireParent2, action3, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.GrimoireSelectionGroup = gridSelectionGroup3

		INSN_1823FD4F8:
		UnityEngine.UI.GridLayoutGroup cloakParent = this.CloakParent
		ulong local29 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(cloakParent, local29) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1823FD5B5
        endif
		ItemGridSelectionEntry itemEntryPrefab4 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup cloakParent2 = this.CloakParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action4 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(itemEntryPrefab4, cloakParent2, action4, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.CloakSelectionGroup = gridSelectionGroup4

		INSN_1823FD5B5:
		UnityEngine.UI.GridLayoutGroup headParent = this.HeadParent
		ulong local38 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(headParent, local38) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1823FD672
        endif
		ItemGridSelectionEntry itemEntryPrefab5 = this.ItemEntryPrefab
		UnityEngine.UI.GridLayoutGroup headParent2 = this.HeadParent
		System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> action5 = new System.Action`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		action5..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> gridSelectionGroup5 = new ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>()

		gridSelectionGroup5..ctor(itemEntryPrefab5, headParent2, action5, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.HeadSelectionGroup = gridSelectionGroup5

		INSN_1823FD672:
		UnityEngine.UI.VerticalLayoutGroup attributesParent = this.AttributesParent
		ulong local47 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(attributesParent, local47) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1823FD736
        endif
		ProjectM.UI.CharacterAttributeEntry attributeEntryPrefab = this.AttributeEntryPrefab
		UnityEngine.UI.VerticalLayoutGroup attributesParent2 = this.AttributesParent
		System.Action`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data> action6 = new System.Action`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data>()

		action6..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry> preInstantiatedAttributeEntries = this.PreInstantiatedAttributeEntries
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data> gridSelectionGroup6 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data>()

		gridSelectionGroup6..ctor(attributeEntryPrefab, attributesParent2, action6, local6, local6, preInstantiatedAttributeEntries) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.AttributesSelectionGroup = gridSelectionGroup6

		INSN_1823FD736:
		WorkstationRecipeGridSelectionEntry recipeEntryPrefab = this.RecipeEntryPrefab
		ulong local57 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(recipeEntryPrefab, local57) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_1823FD835
        endif
		UnityEngine.UI.GridLayoutGroup recipesParent = this.RecipesParent
		ulong local61 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(recipesParent, local61) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_1823FD835
        endif
		WorkstationRecipeGridSelectionEntry recipeEntryPrefab2 = this.RecipeEntryPrefab
		UnityEngine.UI.GridLayoutGroup recipesParent2 = this.RecipesParent
		System.Action`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> action7 = new System.Action`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>()

		action7..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> gridSelectionGroup7 = new ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>()

		gridSelectionGroup7..ctor(recipeEntryPrefab2, recipesParent2, action7, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.RecipesGridSelectionGroup = gridSelectionGroup7

		INSN_1823FD835:
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int64 local72 = 0xFFFFFFFF

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, local72, local6) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__65_7 = ProjectM.UI.InventorySubMenu/<>c.<>9__65_7

		if (<>9__65_7 != 0)
            goto INSN_1823FD946
        endif
		ProjectM.UI.InventorySubMenu/<>c <>c = ProjectM.UI.InventorySubMenu/<>c.<>9
		System.Action`2<InputContextEntry,InputContextEntry/Data> action8 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		action8..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__65_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.InventorySubMenu/<>c.<>9 = action8

		INSN_1823FD946:
		ProjectM.UI.InventorySubMenu/<>c.<>9 = action8
		ProjectM.UI.SimpleStunButton[] tabButtons = this.TabButtons
		this.<CurrentTab>k__BackingField = local6

		while (local6 < tabButtons.Length)
		    ProjectM.UI.InventorySubMenu/<>c__DisplayClass65_0 enumeratorInstance = new ProjectM.UI.InventorySubMenu/<>c__DisplayClass65_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    enumeratorInstance.index = local6
		    ProjectM.UI.SimpleStunButton[] tabButtons2 = this.TabButtons
		    ProjectM.UI.SimpleStunButton simpleStunButton = tabButtons2[local6]
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = simpleStunButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(enumeratorInstance, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.SimpleStunButton[] tabButtons3 = this.TabButtons
		    local6 += 1
		endwhile
        
		ulong local90 = 0
		ulong local91 = 0
		this._Settings = local90
		this._Settings.TransferItemFlag = local91
		this._Settings.RepairItemFlag = local90
		this._Settings.UnEquipItemFlag = local91
		this._Settings.CancelCraftFlag = local90
		this._Settings.GetLocalInventoryEntity = local91
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void StartRunning()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		armorSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup = this.CloakSelectionGroup

		cloakSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup = this.HeadSelectionGroup

		headSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		grimoireSelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		inventorySelectionGroup.ResetState()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup2 = this.ArmorSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup2 = this.InventorySelectionGroup
		armorSelectionGroup2. = inventorySelectionGroup2
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup3 = this.ArmorSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup2 = this.HeadSelectionGroup
		armorSelectionGroup3. = headSelectionGroup2
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup3 = this.HeadSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup4 = this.ArmorSelectionGroup
		headSelectionGroup3. = armorSelectionGroup4
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup2 = this.CloakSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup5 = this.ArmorSelectionGroup
		cloakSelectionGroup2. = armorSelectionGroup5
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup2 = this.GrimoireSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup3 = this.CloakSelectionGroup
		grimoireSelectionGroup2._EntryGroup = cloakSelectionGroup3
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup3 = this.GrimoireSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup6 = this.ArmorSelectionGroup
		grimoireSelectionGroup3. = armorSelectionGroup6
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = this.RecipesGridSelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup3 = this.InventorySelectionGroup
		recipesGridSelectionGroup. = inventorySelectionGroup3
		System.Int32 CurrentTab = this.<CurrentTab>k__BackingField

		if (CurrentTab == 0)
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup4 = this.InventorySelectionGroup
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup7 = this.ArmorSelectionGroup
		    inventorySelectionGroup4. = armorSelectionGroup7
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup5 = this.InventorySelectionGroup
		    ulong local25 = 0
		    System.Int64 local26 = 1

		    inventorySelectionGroup5.SetFocused(local26, local25) //(Boolean focus, Direction direction)
		    return
		    return
		endif
        

		if (CurrentTab == 1)
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup6 = this.InventorySelectionGroup
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup2 = this.RecipesGridSelectionGroup
		    inventorySelectionGroup6. = recipesGridSelectionGroup2
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void OnTabChanged()
		System.Int32 CurrentTab = this.<CurrentTab>k__BackingField

		if (CurrentTab == 0)
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup
		    inventorySelectionGroup. = armorSelectionGroup
		else

		    if (CurrentTab == 1)
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup2 = this.InventorySelectionGroup
		        ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = this.RecipesGridSelectionGroup
		        inventorySelectionGroup2. = recipesGridSelectionGroup
		        ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup2 = this.RecipesGridSelectionGroup
		    endif
            
		    ulong local9 = 0
		    System.Int64 local10 = 1

		    recipesGridSelectionGroup2.SetFocused(local10, local9) //(Boolean focus, Direction direction)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	ProjectM.UI.InventorySubMenu/MenuSettings GetDefaultSettings()
		ulong local2 = 0
		ulong local3 = 0
		this. = local2
		this.m_CachedPtr = local3
		this._Rect = local2
		this.OnDisabled = local3
		this.OpenSound = local2
		this.OpenSoundOld = local3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	ProjectM.UI.InventorySubMenu/MenuSettings get_Settings()
		this. = 
		this.m_CachedPtr = 
		this._Rect = 
		this.OnDisabled = 
		this.OpenSound = 
		this.OpenSoundOld = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void InitStandardWorkstationSettings()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void InitSettings(System.Nullable`1<System.Int32> startTab, System.Nullable`1<ProjectM.InputFlag> useItemFlag, System.Nullable`1<ProjectM.InputFlag> transferItemFlag, System.Nullable`1<ProjectM.InputFlag> splitItemFlag, System.Nullable`1<ProjectM.InputFlag> repairItemFlag, System.Nullable`1<ProjectM.InputFlag> dropItemFlag, System.Nullable`1<ProjectM.InputFlag> unEquipItemFlag, System.Nullable`1<ProjectM.InputFlag> startCraftFlag, System.Nullable`1<ProjectM.InputFlag> cancelCraftFlag, System.Nullable`1<System.Boolean> initStandardDrag, System.Func`1<Unity.Entities.Entity> getLocalUser, System.Func`1<Unity.Entities.Entity> getLocalInventory, System.Func`1<Unity.Entities.Entity> getRemoteInventory)
		this._Settings = 1

		if ( != 0)

		    System.Int32 value = .Value
		    this._Settings.StartTab = value
		endif
        

		if ( == 0)
            goto INSN_1823FAFF6
        endif

		ProjectM.InputFlag value2 = useItemFlag.Value
		this._Settings.UseItemFlag = value2

		INSN_1823FAFF6:

		if ( == 0)
            goto INSN_1823FB012
        endif

		ProjectM.InputFlag value3 = transferItemFlag.Value
		this._Settings.TransferItemFlag = value3

		INSN_1823FB012:

		ProjectM.InputFlag value4 = .Value
		this._Settings.SplitItemFlag = value4

		ProjectM.InputFlag value5 = .Value
		this._Settings.RepairItemFlag = value5

		ProjectM.InputFlag value6 = .Value
		this._Settings.DropItemFlag = value6

		ProjectM.InputFlag value7 = .Value
		this._Settings.UnEquipItemFlag = value7

		ProjectM.InputFlag value8 = .Value
		this._Settings.StartCraftFlag = value8

		ProjectM.InputFlag value9 = .Value
		this._Settings.CancelCraftFlag = value9

		if ( == 0)
            goto INSN_1823FB0EA
        endif

		System.Boolean value10 = .Value
		this._Settings.InitStandardDrag = value10

		INSN_1823FB0EA:

		if (constant43 == 0)
            goto INSN_1823FB106
        endif
		this._Settings.GetLocalUserEntity = 0

		INSN_1823FB106:

		if (constant46 == 0)
            goto INSN_1823FB122
        endif
		this._Settings.GetLocalInventoryEntity = 0

		INSN_1823FB122:

		if (constant49 == 0)
            goto INSN_1823FB13E
        endif
		this._Settings.GetRemoteInventoryEntity = 0

		INSN_1823FB13E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void InitSettings(System.Nullable`1<System.Int32> startTab, System.Nullable`1<System.Boolean> enableUseItems, System.Nullable`1<System.Boolean> enableSplitItems, System.Nullable`1<System.Boolean> enableRepairItems, System.Nullable`1<System.Boolean> enableDropItems, System.Nullable`1<System.Boolean> enableUnEquipItems, System.Nullable`1<System.Boolean> enableStartCraft, System.Nullable`1<System.Boolean> enableCancelCraft, System.Nullable`1<System.Boolean> enableDragInventory, System.Nullable`1<System.Boolean> enableDragEquipment, System.Nullable`1<Unity.Entities.Entity> localInventoryEntity, System.Nullable`1<Unity.Entities.Entity> remoteInventoryEntity, System.Func`1<Unity.Entities.Entity> getLocalUser)

		if ( != 0)

		    System.Int32 value = .Value
		    this._Settings.StartTab = value
		endif
        

		if ( == 0)
            goto INSN_1823FAF2D
        endif

		System.Boolean value2 = .Value
		this._Settings.UseItemFlag = 0

		INSN_1823FAF2D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void OnUpdateFromParent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayerEntity, Unity.Entities.Entity localUserEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventoryLocalizationKeys localizationKeys)
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Collections.Generic.List`1<InputContextEntry/Data> local10 = this._InventoryContextEntriesCache
		ulong local11 = 0

		local10.Clear()
		UnityEngine.Transform local12 = this.TooltipAnchor_Gear
		ulong local13 = 0
		ulong local14 = 0

		UnityEngine.Vector3 local15 = local10.position
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local16 = this.InventorySelectionGroup
		System.Single local17 = local15.z

		System.Boolean local18 = local16.TryGetHoveredEntry()

		if (local18 != False)
		      = local18.

		    System.Boolean local19 = local16.TryGetValue()

		    if (local19 != False)
		          = local13.
		        System.Collections.Generic.List`1<InputContextEntry/Data> local20 = this._InventoryContextEntriesCache
		        ulong local21 = 0
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( != local21)

		            System.Boolean local22 = .HasComponent<ProjectM.Consumable>()

		            if (local22 == False)

		                System.Boolean local23 = .HasComponent<ProjectM.Equippable>()

		                if (local23 == False)
                            goto INSN_1823FBAAD
                        endif

		                System.Boolean local24 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		                if (local24 != False)
		                      = localPlayerEntity.
		                    ulong local25 = 0

		                    System.Boolean local26 = .IsEquipped(localPlayerEntity) //(Entity itemEntity)

		                    if (local26 != False)
		                          = local13.
		                    else
		                          = local13.
		                    else
		                          = local13.
		                    endif
                            
		                    System.Collections.Generic.List`1<InputContextEntry/Data> local27 = this._InventoryContextEntriesCache
		                    ProjectM.InputFlag local28 = this._Settings.UseItemFlag

		                    ProjectM.UI.InputContextsCollection.AddActionToCache()
		                endif
                        
		                ProjectM.InputFlag local29 = this._Settings.DropItemFlag

		                if (local29 == constant46)
                            goto INSN_1823FBAE9
                        endif
		                  = local13.
		                System.Collections.Generic.List`1<InputContextEntry/Data> local30 = this._InventoryContextEntriesCache

		                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                INSN_1823FBAE9:
		                  = local12.

		                System.Boolean local31 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                if (local31 == False)
                            goto INSN_1823FBCFE
                        endif

		                if (local29 == local31)
                            goto INSN_1823FBCFE
                        endif
		                ulong local32 = 0

		                System.Boolean local33 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		                if (local33 == False)
                            goto INSN_1823FBCFE
                        endif
		                ulong local34 = 0

		                [instruction error - managed method being called is null]
		                ulong local35 = 0

		                [instruction error - managed method being called is null]

		                if (local33 == False)
                            goto INSN_1823FBBF8
                        endif

		                TValue local36 = local21.Item

		                local21..ctor(local33) //(T value)

		                INSN_1823FBBF8:

		                if ( == local8)
                            goto INSN_1823FBCFE
                        endif
		                  = local13.
		                ulong local37 = 0

		                [instruction error - managed method being called is null]

		                System.Boolean local38 = ProjectM.UI.GameplayHelper.AffordToRepair()
		                ulong local39 = 0

		                if (local38 == False)
                            goto INSN_1823FBC5F
                        endif

		                UnityEngine.Color local40 = UnityEngine.Color.white

		                INSN_1823FBC5F:

		                UnityEngine.Color local41 = UnityEngine.Color.red
		                System.Collections.Generic.List`1<InputContextEntry/Data> local42 = this._InventoryContextEntriesCache
		                ulong local43 = 0
		                  = local13.

		                local13..ctor(local39) //(T value)
		                ProjectM.InputFlag local44 = this._Settings.SplitItemFlag

		                if (local44 == constant65)
                            goto INSN_1823FBCFE
                        endif
		                  = local13.
		                System.Collections.Generic.List`1<InputContextEntry/Data> local45 = this._InventoryContextEntriesCache

		                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                INSN_1823FBCFE:

		                if ( == local8)
                            goto INSN_1823FBD77
                        endif
		                System.Func`1<Unity.Entities.Entity> local46 = this._Settings.GetRemoteInventoryEntity

		                Unity.Entities.Entity local47 = local46.Invoke()
		                ulong local48 = 0

		                [instruction error - managed method being called is null]
		                ulong local49 = 0

		                [instruction error - managed method being called is null]

		                if (local47 == 0)
                            goto INSN_1823FBD77
                        endif
		                  = local13.
		                System.Collections.Generic.List`1<InputContextEntry/Data> local50 = this._InventoryContextEntriesCache
		                ProjectM.InputFlag local51 = this._Settings.TransferItemFlag

		                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                INSN_1823FBD77:

		                ProjectM.UI.GameplayHelper.GetSalvageInfo()
		                  = local47.
		                ulong local53 = 0

		                local51..ctor(local47) //(T value)

		                TValue local54 = local51.get_Item()
		                  = .

		                if ( <= local8)
                            goto INSN_1823FBE43
                        endif
		                System.Boolean local55 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x480}" == local8

		                INSN_1823FBE43:
		                ulong local56 = 0
		                UnityEngine.Transform local57 = this.TooltipAnchor_Inventory
		                ProjectM.UI.FakeTooltip local58 = this.FakeTooltip
		                ulong local59 = 0

		                UnityEngine.Vector3 local60 = local51.position
		                System.Single local61 = local60.z
		                  = local61.
		                ulong local62 = 0

		                local62..ctor(localPlayerEntity) //(T value)
		                  = localPlayerEntity.
		                ulong local63 = 0

		                local62..ctor(localPlayerEntity) //(T value)

		                local62..ctor(localUserEntity) //(T value)

		                if (local55 == False)
                            goto INSN_1823FBF3B
                        endif
		                System.Collections.Generic.List`1<CostData> local64 = this._SalvageList

		                INSN_1823FBF3B:

		                if (local55 == False)
                            goto INSN_1823FBF71
                        endif
		                ProjectM.UI.FakeTooltip local65 = this.FakeTooltip
		                StunLocalization.LocalizationKey local66 = local65.LKey_Salvageable
		                ulong local67 = 0

		                System.String local68 = StunLocalization.Localization.Get(local62, True) //(LocalizationKey key, Boolean logIfNotExists)

		                INSN_1823FBF71:
		                ulong local69 = 0

		                System.Boolean local70 = local8.SetTooltip()
		                local55 = local70
		            endif
                    
		            System.Int32 local71 = this.<CurrentTab>k__BackingField

		            if (local71 != 0)
                        goto INSN_1823FCB17
                    endif
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local72 = this.ArmorSelectionGroup

		            System.Boolean local73 = local72.TryGetHoveredEntry()

		            if (local73 == False)
                        goto INSN_1823FC15A
                    endif
		              = local73.

		            System.Boolean local74 = local72.TryGetValue()

		            if (local74 == False)
                        goto INSN_1823FC15A
                    endif

		            System.Boolean local75 = this.AddContexAndTooltipToEquippedSlot()

		            INSN_1823FC15A:
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local76 = this.GrimoireSelectionGroup

		            System.Boolean local77 = local76.TryGetHoveredEntry()

		            if (local77 == False)
                        goto INSN_1823FC221
                    endif
		              = local77.

		            System.Boolean local78 = local76.TryGetValue()

		            if (local78 == False)
                        goto INSN_1823FC221
                    endif

		            System.Boolean local79 = this.AddContexAndTooltipToEquippedSlot()
		            local75 = local79

		            INSN_1823FC221:
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local80 = this.CloakSelectionGroup

		            System.Boolean local81 = local80.TryGetHoveredEntry()

		            if (local81 == False)
                        goto INSN_1823FC2E1
                    endif
		              = local81.

		            System.Boolean local82 = local80.TryGetValue()

		            if (local82 == False)
                        goto INSN_1823FC2E1
                    endif

		            System.Boolean local83 = this.AddContexAndTooltipToEquippedSlot()
		            local75 = local83

		            INSN_1823FC2E1:
		            ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local84 = this.HeadSelectionGroup

		            System.Boolean local85 = local84.TryGetHoveredEntry()

		            if (local85 == False)
                        goto INSN_1823FC3A1
                    endif
		              = local85.

		            System.Boolean local86 = local84.TryGetValue()

		            if (local86 == False)
                        goto INSN_1823FC3A1
                    endif

		            System.Boolean local87 = this.AddContexAndTooltipToEquippedSlot()
		            local75 = local87

		            INSN_1823FC3A1:
		            ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data> local88 = this.AttributesSelectionGroup

		            System.Boolean local89 = local88.TryGetHoveredEntry()

		            if (local89 == False)
                        goto INSN_1823FC5EA
                    endif
		            ProjectM.UI.FakeTooltip local90 = this.FakeTooltip
		              = local89.
		            ProjectM.UI.AttributeKeysSetting local91 = this.AttributeKeys
		              = local88.
		            ProjectM.UI.AttributeKeys local92 = local91.Keys
		            ulong local93 = 0

		            System.String local94 = StunLocalization.Localization.Get()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean AddContexAndTooltipToEquippedSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayerEntity, Unity.Entities.Entity localUserEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventoryLocalizationKeys localizationKeys, UnityEngine.Vector3 gearTooltipPos, ItemGridSelectionEntry hoveredItem)
		ulong local10 = 0
		ulong local12 = 0
		System.Int32 2 = 2

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		ProjectM.UI.InputContextsCollection.AddActionToCache()
		ProjectM.InputFlag dropItemFlag = this._Settings.DropItemFlag

		if (dropItemFlag != constant15)

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		endif
        
		  = local12.

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		if (boolean == False)
            goto INSN_1823F9BF5
        endif

		if (entityManager == boolean)
            goto INSN_1823F9BF5
        endif

		System.Boolean boolean2 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean2 == False)
            goto INSN_1823F9BF5
        endif
		ulong local19 = 0

		[instruction error - managed method being called is null]
		System.Int32 local21 = localUserEntity.Index

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_1823F9B27
        endif
		  = boolean2.

		TValue item = local21.Item

		local21..ctor()

		INSN_1823F9B27:

		if ( == local10)
            goto INSN_1823F9BF5
        endif
		  = local12.
		ulong local24 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = ProjectM.UI.GameplayHelper.AffordToRepair()

		if (boolean3 == False)
            goto INSN_1823F9B7F
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_1823F9B7F:

		UnityEngine.Color red = UnityEngine.Color.red

		..ctor()

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_1823F9BF5:
		ProjectM.UI.FakeTooltip fakeTooltip = this.FakeTooltip
		  = local12.

		..ctor(localPlayerEntity) //(T value)
		  = local12.

		..ctor(localPlayerEntity) //(T value)
		ulong local35 = 0
		ulong local36 = 0
		  = local35.

		System.Boolean boolean4 = fakeTooltip.SetTooltip()
		return boolean4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void HandleInput(Unity.Entities.EntityManager entityManager, ProjectM.InputState inputState, Unity.Entities.EntityQuery getItemDataQuery, ProjectM.GameDataSystem gameDataSystem, System.Boolean allowTransfer)
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local9 = this.InventorySelectionGroup
		ProjectM.InputFlag local10 = inputState.InputsDown
		ProjectM.InputFlag local12 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local13 = inputState.InputsPressedInThisContext
		System.Single local14 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local15 = inputState.MouseWorldPositionPlayerPlane
		System.Single local16 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local9.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local17 = this.ArmorSelectionGroup
		ProjectM.InputFlag local18 = inputState.InputsDown
		ProjectM.InputFlag local20 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local21 = inputState.InputsPressedInThisContext
		System.Single local22 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local23 = inputState.MouseWorldPositionPlayerPlane
		System.Single local24 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local17.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local25 = this.CloakSelectionGroup
		ProjectM.InputFlag local26 = inputState.InputsDown
		ProjectM.InputFlag local28 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local29 = inputState.InputsPressedInThisContext
		System.Single local30 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local31 = inputState.MouseWorldPositionPlayerPlane
		System.Single local32 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local25.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local33 = this.HeadSelectionGroup
		ProjectM.InputFlag local34 = inputState.InputsDown
		ProjectM.InputFlag local36 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local37 = inputState.InputsPressedInThisContext
		System.Single local38 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local39 = inputState.MouseWorldPositionPlayerPlane
		System.Single local40 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local33.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local41 = this.GrimoireSelectionGroup
		ProjectM.InputFlag local42 = inputState.InputsDown
		ProjectM.InputFlag local44 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local45 = inputState.InputsPressedInThisContext
		System.Single local46 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local47 = inputState.MouseWorldPositionPlayerPlane
		System.Single local48 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local41.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> local49 = this.RecipesGridSelectionGroup
		ProjectM.InputFlag local50 = inputState.InputsDown
		ProjectM.InputFlag local52 = inputState.InputsUpInThisContext
		ProjectM.InputFlag local53 = inputState.InputsPressedInThisContext
		System.Single local54 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 local55 = inputState.MouseWorldPositionPlayerPlane
		System.Single local56 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		local49.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local57 = this.InventorySelectionGroup

		if ( != local6)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean IsCraftingTabOpen()
		UnityEngine.RectTransform[] tabs = this.Tabs

		if (tabs != 0)

		    if (tabs.Length > 1)
		        UnityEngine.RectTransform local2 = tabs[1]

		        UnityEngine.GameObject gameObject = local2.gameObject

		        System.Boolean activeSelf = gameObject.activeSelf
		        return activeSelf
		    endif
            
		    ulong local7 = 0
		    return local7
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean IsInventoryTabOpen()
		UnityEngine.RectTransform[] tabs = this.Tabs

		if (tabs != 0)
		    System.Int32 length = tabs.Length

		    if (length != 0)
		        UnityEngine.RectTransform local3 = tabs[0]

		        UnityEngine.GameObject gameObject = local3.gameObject

		        System.Boolean activeSelf = gameObject.activeSelf
		        return activeSelf
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean IsHovered()
		ProjectM.UI.BlockerArea local1 = this.InputBlocker
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean local4 = UnityEngine.Object.op_Inequality(local1, local3) //(Object x, Object y)

		if (local4 != False)
		    ProjectM.UI.BlockerArea local5 = this.InputBlocker

		    if (local5._Hovered != False)
                goto INSN_1823FB4FA
            endif
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local6 = this.InventorySelectionGroup
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1823FB40D
        endif

		System.Boolean local8 = local6.TryGetHoveredEntry(local7) //(T& entry)

		if (local8 != False)
            goto INSN_1823FB4FA
        endif

		INSN_1823FB40D:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local9 = this.CloakSelectionGroup

		if (local9 == 0)
            goto INSN_1823FB432
        endif

		System.Boolean local10 = local9.TryGetHoveredEntry(local7) //(T& entry)

		if (local10 != False)
            goto INSN_1823FB4FA
        endif

		INSN_1823FB432:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = this.HeadSelectionGroup

		if (local11 == 0)
            goto INSN_1823FB457
        endif

		System.Boolean local12 = local11.TryGetHoveredEntry(local7) //(T& entry)

		if (local12 != False)
            goto INSN_1823FB4FA
        endif

		INSN_1823FB457:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local13 = this.ArmorSelectionGroup

		if (local13 == 0)
            goto INSN_1823FB47C
        endif

		System.Boolean local14 = local13.TryGetHoveredEntry(local7) //(T& entry)

		if (local14 != False)
            goto INSN_1823FB4FA
        endif

		INSN_1823FB47C:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local15 = this.GrimoireSelectionGroup

		if (local15 == 0)
            goto INSN_1823FB49D
        endif

		System.Boolean local16 = local15.TryGetHoveredEntry(local7) //(T& entry)

		if (local16 != False)
            goto INSN_1823FB4FA
        endif

		INSN_1823FB49D:
		ProjectM.UI.SimpleStunButton[] local17 = this.TabButtons

		if (local17 == 0)
            goto INSN_1823FB507
        endif

		if (local17.Length == local7)
            goto INSN_1823FB507
        endif

		while (local7 < local17.Length)
		    ProjectM.UI.SimpleStunButton local18 = local17[local7]
		    ulong local19 = 0

		    UnityEngine.GameObject local20 = local18.gameObject
		    ulong local21 = 0

		    System.Boolean local22 = ProjectM.UI.SomeHelperClass.IsPointerOverUIElement(local20) //(GameObject gameObject)

		    if (local22 == False)
		        ProjectM.UI.SimpleStunButton[] local23 = this.TabButtons
		        local7 += 1
		    endwhile
            
		    goto INSN_1823FB507
            
		    return True

		    INSN_1823FB507:
		    ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> local24 = this.RecipesGridSelectionGroup

		    if (local24 != 0)
                goto INSN_1823FB51E
            endif
		    return local24

		    INSN_1823FB51E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean IsAnySlotHovered()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.InventorySelectionGroup

		if (inventorySelectionGroup != 0)

		    System.Boolean boolean = inventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean != False)
                goto INSN_1823FB2C7
            endif
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup = this.CloakSelectionGroup

		if (cloakSelectionGroup == 0)
            goto INSN_1823FB264
        endif

		System.Boolean boolean2 = cloakSelectionGroup.TryGetHoveredEntry()

		if (boolean2 != False)
            goto INSN_1823FB2C7
        endif

		INSN_1823FB264:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup = this.HeadSelectionGroup

		if (headSelectionGroup == 0)
            goto INSN_1823FB285
        endif

		System.Boolean boolean3 = headSelectionGroup.TryGetHoveredEntry()

		if (boolean3 != False)
            goto INSN_1823FB2C7
        endif

		INSN_1823FB285:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = this.ArmorSelectionGroup

		if (armorSelectionGroup == 0)
            goto INSN_1823FB2A6
        endif

		System.Boolean boolean4 = armorSelectionGroup.TryGetHoveredEntry()

		if (boolean4 != False)
            goto INSN_1823FB2C7
        endif

		INSN_1823FB2A6:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = this.GrimoireSelectionGroup

		if (grimoireSelectionGroup == 0)
            goto INSN_1823FB2CF
        endif

		System.Boolean boolean5 = grimoireSelectionGroup.TryGetHoveredEntry()

		if (boolean5 == False)
            goto INSN_1823FB2CF
        endif

		INSN_1823FB2C7:
		return True

		INSN_1823FB2CF:
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Boolean IsAnyButtonHovered()
		ProjectM.UI.SimpleStunButton[] tabButtons = this.TabButtons

		if (tabButtons != 0)

		    if (tabButtons.Length != 0)
		        ulong local2 = 0

		        while (local2 < tabButtons.Length)
		            ProjectM.UI.SimpleStunButton simpleStunButton = tabButtons[local2]

		            UnityEngine.GameObject gameObject = simpleStunButton.gameObject

		            System.Boolean isPointerOverUIElement = ProjectM.UI.SomeHelperClass.IsPointerOverUIElement(gameObject) //(GameObject gameObject)

		            if (isPointerOverUIElement == False)
		                ProjectM.UI.SimpleStunButton[] tabButtons2 = this.TabButtons
		                local2 += 1
		            endwhile
                    
		            goto INSN_1823FB1CA
                    
		            return True
		        endif
                
		        ulong local9 = 0
		        return local9
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void .ctor()
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._InventoryContextEntriesCache = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_0(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		System.Boolean showActionKeys = this.ShowActionKeys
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

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_1(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_2(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_3(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_4(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data)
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

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_5(ProjectM.UI.CharacterAttributeEntry entry, ProjectM.UI.CharacterAttributeEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.
		ProjectM.UI.CharacterAttributeEntry/AttributeValue value = data.Value

		ProjectM.UI.CharacterAttributeEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__65_6(WorkstationRecipeGridSelectionEntry entry, WorkstationRecipeGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		System.Single rarityValue = data.RarityValue
		System.Single timeLeft = data.TimeLeft
		  = data.
		System.Boolean isActive = data.IsActive

		WorkstationRecipeGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()


