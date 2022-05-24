Type: <>c__DisplayClass24_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.InventorySubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0
		ulong local10 = 0
		System.Int32 88 = 88
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1 enumeratorInstance = new ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1()

		enumeratorInstance.Dispose()
		enumeratorInstance.CS$<>8__locals1 = this
		enumeratorInstance.menu = menu
		ulong local14 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.InventorySubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.InventorySubMenuMapper/InventoryTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.InventorySubMenuMapper/InventoryTarget componentData = .GetComponentData<ProjectM.UI.InventorySubMenuMapper/InventoryTarget>(menuEntity) //(Entity entity)
		else
		endif
        
		ulong local23 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_1807FB7B4
        endif
		ProjectM.UI.InventorySubMenuMapper <>4__this3 = this.<>4__this

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( <= 0)
            goto INSN_1807FB740
        endif
		  = .

		System.Boolean boolean2 = .TryGetSyncedEntity()

		INSN_1807FB740:
		System.Int64 local33 = 1
		ulong local34 = 0
		throw new System.MissingMethodException()

		if (constant95 != 0)
            goto INSN_1807FD38C
        endif

		if (local33 == 0)
            goto INSN_1807FB7B4
        endif
		System.UInt32 local37 = local33 - 1

		INSN_1807FB7B4:
		ProjectM.UI.InventorySubMenu menu = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton[] tabButtons = menu.TabButtons
		System.Int32 length = tabButtons.Length

		if (local34 >= length)
            goto INSN_1807FB887
        endif
		System.Boolean local41 = local34 == menu.<CurrentTab>k__BackingField
		ProjectM.UI.SimpleStunButton simpleStunButton = tabButtons[local34]

		simpleStunButton.ForceHilight = local41
		ProjectM.UI.InventorySubMenu menu2 = enumeratorInstance.menu
		UnityEngine.RectTransform[] tabs = menu2.Tabs
		UnityEngine.RectTransform rectTransform = tabs[local34]

		UnityEngine.GameObject gameObject = rectTransform.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local41) //(GameObject gameObject, Boolean isActive)
		local34 += 1

		INSN_1807FB887:
		  = gameObject.

		gameObject.Clear()

		Unity.Entities.EntityManager entityManager3 = gameObject.EntityManager

		ItemGridSelectionEntry.CreateInventorySlotDatas()
		ProjectM.UI.InventorySubMenu menu3 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = menu3.InventorySelectionGroup
		  = entityManager3.

		inventorySelectionGroup.Refresh()
		  = inventorySelectionGroup.

		System.Int32 itemCount = inventorySelectionGroup.GetItemCount()
		ProjectM.UI.InventorySubMenu menu4 = enumeratorInstance.menu
		System.Int32 CurrentTab = menu4.<CurrentTab>k__BackingField

		if (CurrentTab != 0)
            goto INSN_1807FC1DA
        endif

		if (menu4.ArmorSelectionGroup == 0)
            goto INSN_1807FBACD
        endif
		  = itemCount.

		menu4.Clear()

		.Clear()
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.InventorySubMenu menu5 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = menu5.ArmorSelectionGroup

		armorSelectionGroup.Refresh()
		ProjectM.UI.InventorySubMenu menu6 = enumeratorInstance.menu

		INSN_1807FBACD:

		if (menu6.GrimoireSelectionGroup == 0)
            goto INSN_1807FBC3C
        endif
		  = itemCount.

		menu6.Clear()

		.Clear()
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.InventorySubMenu menu7 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = menu7.GrimoireSelectionGroup

		grimoireSelectionGroup.Refresh()
		ProjectM.UI.InventorySubMenu menu8 = enumeratorInstance.menu

		INSN_1807FBC3C:

		if (menu8.CloakSelectionGroup == 0)
            goto INSN_1807FBDAB
        endif
		  = itemCount.

		menu8.Clear()

		.Clear()
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.InventorySubMenu menu9 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup = menu9.CloakSelectionGroup

		cloakSelectionGroup.Refresh()
		ProjectM.UI.InventorySubMenu menu10 = enumeratorInstance.menu

		INSN_1807FBDAB:

		if (menu10.HeadSelectionGroup == 0)
            goto INSN_1807FBF1A
        endif
		  = itemCount.

		menu10.Clear()

		.Clear()
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		  = itemCount.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.InventorySubMenu menu11 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup = menu11.HeadSelectionGroup

		headSelectionGroup.Refresh()
		ProjectM.UI.InventorySubMenu menu12 = enumeratorInstance.menu

		INSN_1807FBF1A:
		ProjectM.UI.SimpleStunButton takeAllButton = menu12.TakeAllButton
		ulong local85 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(takeAllButton, local85) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1807FBF83
        endif
		ProjectM.UI.InventorySubMenu menu13 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton takeAllButton2 = menu13.TakeAllButton
		System.Boolean local89 = itemCount > 0

		takeAllButton2.interactable = local89

		INSN_1807FBF83:
		ProjectM.UI.InventorySubMenu menu14 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton sortButton = menu14.SortButton
		ulong local94 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(sortButton, local94) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1807FBFF1
        endif
		ProjectM.UI.InventorySubMenu menu15 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton sortButton2 = menu15.SortButton
		System.Boolean local98 = itemCount > 1

		sortButton2.interactable = local98

		INSN_1807FBFF1:
		ProjectM.UI.InventorySubMenu menu16 = enumeratorInstance.menu

		if (menu16.AttributesSelectionGroup == 0)
            goto INSN_1807FC19F
        endif
		LocalizedText headerText = menu16.HeaderText

		headerText.Clear()

		.Clear()
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Network.LocalControlled, ProjectM.Health, ProjectM.UnitStats, ProjectM.Equipment, ProjectM.Movement, ProjectM.ResistanceData>()
		ProjectM.UI.InventorySubMenu menu17 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup2 = menu17.ArmorSelectionGroup

		if (armorSelectionGroup2 == 0)
            goto INSN_1807FC163
        endif

		armorSelectionGroup2.Refresh()
		ProjectM.UI.InventorySubMenu menu18 = enumeratorInstance.menu

		INSN_1807FC163:
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data> attributesSelectionGroup = menu18.AttributesSelectionGroup

		attributesSelectionGroup.Refresh()

		INSN_1807FC19F:
		return

		INSN_1807FC1DA:

		if (constant246 != 1)
            goto INSN_1807FC19F
        endif
		UnityEngine.Transform tooltipAnchor_Gear = menu18.TooltipAnchor_Gear

		tooltipAnchor_Gear.Clear()

		tooltipAnchor_Gear.Clear()

		Unity.Entities.EntityManager entityManager4 = tooltipAnchor_Gear.EntityManager

		System.Boolean boolean5 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean5 == False)
            goto INSN_1807FC37D
        endif

		Unity.Entities.EntityManager entityManager5 = entityManager4.EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.UnlockedRecipeElement>(local3) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1807FC37D
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer = .GetBuffer<ProjectM.UnlockedRecipeElement>()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1807FC37D
        endif

		ProjectM.UnlockedRecipeElement item = .Item

		if (item == 0)
            goto INSN_1807FC363
        endif
		ProjectM.PrefabGUID local137 = item.UnlockedRecipe

		System.Boolean boolean7 = item.Add(local137) //(T item)

		INSN_1807FC363:
		local34 += 1

		System.Int32 length3 = .Length

		INSN_1807FC37D:
		ulong local140 = 0

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(local140) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1807FD18A
        endif

		Unity.Entities.EntityManager entityManager8 = .EntityManager


