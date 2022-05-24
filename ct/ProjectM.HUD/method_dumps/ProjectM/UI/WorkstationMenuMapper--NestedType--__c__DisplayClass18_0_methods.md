Type: <>c__DisplayClass18_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.WorkstationMenu menu)
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		ProjectM.UI.WorkstationMenuMapper <>4__this = this.<>4__this

		Unity.Entities.World world = <>4__this.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		ProjectM.UI.WorkstationMenuMapper <>4__this2 = this.<>4__this

		Unity.Entities.World world2 = <>4__this2.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.WorkstationMenuMapper <>4__this3 = this.<>4__this

		Unity.Entities.Entity localPlayer = <>4__this3.GetLocalPlayer()
		ProjectM.UI.WorkstationMenuMapper <>4__this4 = this.<>4__this

		Unity.Entities.Entity localUser = <>4__this4.GetLocalUser()
		ProjectM.UI.WorkstationMenuMapper <>4__this5 = this.<>4__this
		ProjectM.UI.InventorySubMenu _InventorySubMenu = <>4__this5._InventorySubMenu

		Unity.Entities.EntityManager entityManager = <>4__this5.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.WorkstationMenuMapper <>4__this6 = this.<>4__this
		System.Collections.Generic.List`1<InputContextEntry/Data> _WorkstationContextEntriesCache = <>4__this6._WorkstationContextEntriesCache

		_WorkstationContextEntriesCache.Clear()
		ProjectM.UI.WorkstationMenuMapper <>4__this7 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu = <>4__this7._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> recipesGridSelectionGroup = _WorkstationSubMenu.RecipesGridSelectionGroup

		System.Boolean boolean = recipesGridSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		    ProjectM.UI.WorkstationMenuMapper <>4__this8 = this.<>4__this
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    System.Boolean isActiveAndEnabled = .isActiveAndEnabled

		    if (isActiveAndEnabled != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        ProjectM.UI.WorkstationMenuMapper <>4__this9 = this.<>4__this
		        System.Int64 local44 = 0x1000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		    endif
            
		      = isActiveAndEnabled.

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)
                goto INSN_181894645
            endif
		    ProjectM.UI.WorkstationMenuMapper <>4__this10 = this.<>4__this
		    ulong local48 = 0

		    Unity.Entities.EntityManager entityManager2 = <>4__this10.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = <>4__this10.GetBuffer<ProjectM.RecipeOutputBuffer>(local48) //(Entity entity)

		    if ( != local4)
                goto INSN_181894455
            endif
		    ProjectM.UI.WorkstationMenuMapper <>4__this11 = this.<>4__this
		    ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu2 = <>4__this11._WorkstationSubMenu

		    System.String string = StunLocalization.Localization.Get()

		    INSN_181894455:
		    ProjectM.UI.WorkstationMenuMapper <>4__this12 = this.<>4__this
		    ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu3 = <>4__this12._WorkstationSubMenu
		    UnityEngine.Transform tooltipAnchor = _WorkstationSubMenu3.TooltipAnchor

		    UnityEngine.Vector3 position = <>4__this12.position
		    ulong local63 = 0

		    ProjectM.RecipeOutputBuffer item = <>4__this12.Item
		    ulong local66 = 0

		    <>4__this12..ctor(localPlayer) //(T value)
		      = local66.
		    ulong local69 = 0
		    ProjectM.PrefabGUID local71 = item.Guid

		    System.Boolean boolean3 = <>4__this12.SetTooltip()
		endif
        
		ProjectM.UI.WorkstationMenuMapper <>4__this13 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu4 = <>4__this13._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = _WorkstationSubMenu4.BonusesSelectionGroup

		System.Boolean boolean4 = bonusesSelectionGroup.TryGetHoveredEntry()

		if (boolean4 == False)
            goto INSN_1818949B8
        endif
		System.Int64 local77 = 1
		  = boolean4.
		StunLocalization.LocalizedKeyValue[] local78 = new StunLocalization.LocalizedKeyValue[1]

		if ( == local4)
            goto INSN_181894701
        endif
		local77 += 224

		T value = .Value

		System.String string2 = StunLocalization.Localization.Get()

		INSN_181894701:

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		ulong local85 = 0
		local78[0] = constant86
		local78[0] = local86
		local78[0] = local87
		local78[0] = local88

		System.Boolean boolean5 = .Set(local85, local78) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.WorkstationMenuMapper <>4__this14 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu5 = <>4__this14._WorkstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip = _WorkstationSubMenu5.FakeTooltip
		UnityEngine.Transform tooltipAnchor2 = _WorkstationSubMenu5.TooltipAnchor

		UnityEngine.Vector3 position2 = <>4__this14.position
		Unity.Entities.Entity _InventorySubMenuEntity = <>4__this14._InventorySubMenuEntity
		  = _InventorySubMenuEntity.
		System.Single single = position2.z
		  = <>4__this14.

		System.Boolean boolean6 = fakeTooltip.SetTooltip()

		INSN_1818949B8:
		ProjectM.UI.WorkstationMenuMapper <>4__this15 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu6 = <>4__this15._WorkstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemOutputGridSelectionGroup = _WorkstationSubMenu6.ItemOutputGridSelectionGroup

		System.Boolean boolean7 = itemOutputGridSelectionGroup.TryGetHoveredEntry()

		if (boolean7 == False)
            goto INSN_181894F8E
        endif
		  = boolean7.

		System.Boolean boolean8 = itemOutputGridSelectionGroup.TryGetValue()

		if (boolean8 == False)
            goto INSN_181894F8E
        endif
		ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		ProjectM.UI.WorkstationMenuMapper <>4__this16 = this.<>4__this
		System.Int32 2 = 2

		ProjectM.UI.InputContextsCollection.AddActionToCache()
		ProjectM.UI.InventoryLocalizationKeys localizationKeys5 = menu.LocalizationKeys
		ProjectM.UI.WorkstationMenuMapper <>4__this17 = this.<>4__this
		System.Int64 local119 = 0x80000000

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		if ( <= 1)
            goto INSN_181894B57
        endif
		ProjectM.UI.InventoryLocalizationKeys localizationKeys6 = menu.LocalizationKeys
		ProjectM.UI.WorkstationMenuMapper <>4__this18 = this.<>4__this
		System.Int64 local124 = 0x10000000

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_181894B57:
		ProjectM.UI.WorkstationMenuMapper <>4__this19 = this.<>4__this
		ulong local126 = 0

		Unity.Entities.EntityManager entityManager3 = <>4__this19.EntityManager
		  = local126.

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		if (boolean9 == False)
            goto INSN_181894D4A
        endif

		if (boolean9 == False)
            goto INSN_181894D4A
        endif
		Unity.Entities.EntityManager entityManager4 = this.entityManager

		System.Boolean boolean10 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean10 == False)
            goto INSN_181894D4A
        endif
		ulong local132 = 0

		[instruction error - managed method being called is null]
		Unity.Entities.EntityDataAccess* local134 = entityManager4.m_EntityDataAccess

		[instruction error - managed method being called is null]

		if (boolean10 == False)
            goto INSN_181894C65
        endif

		TValue item2 = local134.Item

		local134..ctor(boolean10) //(T value)

		INSN_181894C65:
		ProjectM.UI.WorkstationMenuMapper <>4__this20 = this.<>4__this
		  = local134.

		System.Boolean boolean11 = ProjectM.UI.GameplayHelper.AffordToRepair()
		ulong local141 = 0

		if (boolean11 == False)
            goto INSN_181894CBD
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_181894CBD:

		UnityEngine.Color red = UnityEngine.Color.red
		ProjectM.UI.InventoryLocalizationKeys localizationKeys7 = menu.LocalizationKeys
		ProjectM.UI.WorkstationMenuMapper <>4__this21 = this.<>4__this

		local134..ctor(local141) //(T value)
		System.Int64 local149 = 0x8000000000000

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_181894D4A:
		Unity.Entities.EntityManager entityManager5 = this.entityManager
		  = local141.

		local149..ctor(local141) //(T value)

		System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		ProjectM.UI.WorkstationMenuMapper <>4__this22 = this.<>4__this
		  = nullable.
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu7 = <>4__this22._WorkstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip2 = _WorkstationSubMenu7.FakeTooltip
		UnityEngine.Transform tooltipAnchor3 = _WorkstationSubMenu7.TooltipAnchor

		UnityEngine.Vector3 position3 = <>4__this22.position
		  = position3.

		<>4__this22..ctor(localPlayer) //(T value)
		  = localPlayer.

		<>4__this22..ctor(localPlayer) //(T value)
		ProjectM.UI.WorkstationMenuMapper <>4__this23 = this.<>4__this
		Unity.Entities.Entity _Target = <>4__this23._Target

		<>4__this22..ctor(_Target) //(T value)
		ulong local165 = 0
		Unity.Entities.EntityDataAccess* local166 = entityManager5.m_EntityDataAccess

		System.Boolean boolean12 = fakeTooltip2.SetTooltip()

		INSN_181894F8E:

		if (boolean12 != False)
            goto INSN_181894FC0
        endif
		ProjectM.UI.WorkstationMenuMapper <>4__this24 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu8 = <>4__this24._WorkstationSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip3 = _WorkstationSubMenu8.FakeTooltip

		fakeTooltip3.DisableTooltip()

		INSN_181894FC0:
		ProjectM.UI.WorkstationMenuMapper <>4__this25 = this.<>4__this
		ProjectM.UI.WorkstationSubMenu _WorkstationSubMenu9 = <>4__this25._WorkstationSubMenu
		ProjectM.UI.InputContextsCollection controllerInputContexts = _WorkstationSubMenu9.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		System.Collections.Generic.List`1<InputContextEntry/Data> _WorkstationContextEntriesCache2 = <>4__this25._WorkstationContextEntriesCache

		entryGroup.RefreshEntries(_WorkstationContextEntriesCache2) //(List`1 entryData)
		return
		throw new System.NullReferenceException()


