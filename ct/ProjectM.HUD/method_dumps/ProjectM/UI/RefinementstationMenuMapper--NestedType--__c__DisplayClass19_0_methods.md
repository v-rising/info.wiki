Type: <>c__DisplayClass19_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass19_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass19_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.RefinementstationMenu menu)
		ulong local4 = 0
		System.Int32 96 = 96
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		ProjectM.UI.RefinementstationMenuMapper <>4__this = this.<>4__this
		System.Collections.Generic.List`1<InputContextEntry/Data> _RefinementStationContextEntriesCache = <>4__this._RefinementStationContextEntriesCache

		_RefinementStationContextEntriesCache.Clear()
		ProjectM.UI.RefinementstationMenuMapper <>4__this2 = this.<>4__this

		Unity.Entities.World world = <>4__this2.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		ProjectM.UI.RefinementstationMenuMapper <>4__this3 = this.<>4__this

		Unity.Entities.World world2 = <>4__this3.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.RefinementstationMenuMapper <>4__this4 = this.<>4__this

		Unity.Entities.Entity localPlayer = <>4__this4.GetLocalPlayer()
		ProjectM.UI.RefinementstationMenuMapper <>4__this5 = this.<>4__this

		Unity.Entities.Entity localUser = <>4__this5.GetLocalUser()
		ProjectM.UI.RefinementstationMenuMapper <>4__this6 = this.<>4__this
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu = <>4__this6._RefinementstationSubMenu
		UnityEngine.RectTransform tooltipAnchor_Recipes = _RefinementstationSubMenu.TooltipAnchor_Recipes

		UnityEngine.Vector3 position = <>4__this5.position
		ProjectM.UI.RefinementstationMenuMapper <>4__this7 = this.<>4__this
		ProjectM.UI.InventorySubMenu _InventorySubMenu = <>4__this7._InventorySubMenu

		Unity.Entities.EntityManager entityManager = <>4__this7.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.RefinementstationMenuMapper <>4__this8 = this.<>4__this
		ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu2 = <>4__this8._RefinementstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _RefinementstationSubMenu2.InputInventorySelectionGroup

		System.Boolean boolean = inputInventorySelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = inputInventorySelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        ProjectM.UI.RefinementstationMenuMapper <>4__this9 = this.<>4__this
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        ProjectM.UI.RefinementstationMenuMapper <>4__this10 = this.<>4__this
		        System.Int64 local52 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            ProjectM.UI.RefinementstationMenuMapper <>4__this11 = this.<>4__this
		            System.Int64 local57 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ProjectM.UI.RefinementstationMenuMapper <>4__this12 = this.<>4__this
		        ulong local59 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this12.EntityManager
		          = local59.

		        <>4__this12..ctor(local59) //(T value)

		        System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		        ProjectM.UI.RefinementstationMenuMapper <>4__this13 = this.<>4__this
		          = nullable.
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu3 = <>4__this13._RefinementstationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip = _RefinementstationSubMenu3.FakeTooltip
		        UnityEngine.Transform tooltipAnchor = _RefinementstationSubMenu3.TooltipAnchor

		        UnityEngine.Vector3 position2 = <>4__this13.position
		          = position2.

		        <>4__this13..ctor(localPlayer) //(T value)
		          = localPlayer.

		        <>4__this13..ctor(localPlayer) //(T value)
		        ulong local72 = 0
		        ulong local73 = 0
		        Unity.Entities.EntityDataAccess* local74 = entityManager2.m_EntityDataAccess

		        System.Boolean boolean3 = fakeTooltip.SetTooltip()
		        ProjectM.UI.RefinementstationMenuMapper <>4__this14 = this.<>4__this
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu4 = <>4__this14._RefinementstationSubMenu

		        System.Boolean boolean4 = _RefinementstationSubMenu4.TryGetHoveredRecipeEntryItem()
		        ProjectM.UI.RefinementstationMenuMapper <>4__this15 = this.<>4__this

		        if (boolean4 != False)
                    goto INSN_182826C90
                endif
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu5 = <>4__this15._RefinementstationSubMenu
		        ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup = _RefinementstationSubMenu5.RecipesSelectionGroup

		        System.Boolean boolean5 = recipesSelectionGroup.TryGetHoveredEntry()

		        if (boolean5 == False)
                    goto INSN_182826DFB
                endif
		        ProjectM.UI.RefinementstationMenuMapper <>4__this16 = this.<>4__this
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu6 = <>4__this16._RefinementstationSubMenu
		        System.Collections.Generic.List`1<ProjectM.PrefabGUID> storedRecipes = _RefinementstationSubMenu6.StoredRecipes
		          = <>4__this16.

		        System.Boolean boolean6 = storedRecipes.Contains()

		        if (boolean6 != False)
                    goto INSN_18282629C
                endif

		        if ( == local4)
                    goto INSN_18282629C
                endif
		        ProjectM.UI.RefinementstationMenuMapper <>4__this17 = this.<>4__this
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu7 = <>4__this17._RefinementstationSubMenu
		        System.Collections.Generic.List`1<ProjectM.PrefabGUID> storedRecipes2 = _RefinementstationSubMenu7.StoredRecipes
		          = boolean6.

		        storedRecipes2.Add()

		        INSN_18282629C:
		        ProjectM.UI.RefinementstationMenuMapper <>4__this18 = this.<>4__this
		        ulong local94 = 0

		        Unity.Entities.EntityManager entityManager3 = <>4__this18.EntityManager
		        ProjectM.UI.RefinementstationMenuMapper <>4__this19 = this.<>4__this

		        ProjectM.CastleWorkstation componentData = <>4__this18.GetComponentData<ProjectM.CastleWorkstation>(local94) //(Entity entity)
		        ProjectM.UI.RefinementstationMenuMapper <>4__this20 = this.<>4__this
		        ulong local101 = 0

		        Unity.Entities.EntityManager entityManager4 = <>4__this20.EntityManager
		        ProjectM.UI.RefinementstationMenuMapper <>4__this21 = this.<>4__this

		        ProjectM.Refinementstation componentData2 = <>4__this20.GetComponentData<ProjectM.Refinementstation>(local101) //(Entity entity)
		        ProjectM.UI.RefinementstationMenuMapper <>4__this22 = this.<>4__this
		        ulong local110 = 0

		        Unity.Entities.EntityManager entityManager5 = <>4__this22.EntityManager
		        ProjectM.UI.RefinementstationMenuMapper <>4__this23 = this.<>4__this

		        Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = <>4__this22.GetBuffer<ProjectM.StationBonusBuffer>(local110) //(Entity entity)
		        ProjectM.UI.RefinementstationMenuMapper <>4__this24 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this24.EntityManager
		        ProjectM.UI.RefinementstationMenuMapper <>4__this25 = this.<>4__this
		        Unity.Entities.Entity _Target = <>4__this25._Target

		        System.Boolean boolean7 = <>4__this24.HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(_Target) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_18282648F
                endif
		        ProjectM.UI.RefinementstationMenuMapper <>4__this26 = this.<>4__this
		        ulong local123 = 0

		        Unity.Entities.EntityManager entityManager7 = <>4__this26.EntityManager
		        ProjectM.UI.RefinementstationMenuMapper <>4__this27 = this.<>4__this

		        ProjectM.CastleBuilding.CastleHeartConnection componentData3 = <>4__this26.GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(local123) //(Entity entity)
		        ProjectM.UI.RefinementstationMenuMapper <>4__this28 = this.<>4__this
		          = componentData3.

		        Unity.Entities.EntityManager entityManager8 = <>4__this28.EntityManager

		        System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		        if (boolean8 == False)
                    goto INSN_18282648F
                endif

		        System.Boolean isProcessing = entityManager8.IsProcessing

		        INSN_18282648F:

		        System.Single resourceRequirementsMultiplier = entityManager8.GetResourceRequirementsMultiplier()
		        ProjectM.UI.RefinementstationMenuMapper <>4__this29 = this.<>4__this
		        System.Collections.Generic.List`1<CostData> _RecipeRequirements = <>4__this29._RecipeRequirements

		        _RecipeRequirements.Clear()
		          = isProcessing.

		        TValue item = _RecipeRequirements.Item

		        Unity.Entities.DynamicBuffer`1<CostData> item2 = _RecipeRequirements.Item

		        Unity.Collections.NativeArray`1<CostData> nativeArray = _RecipeRequirements.AsNativeArray()
		        ProjectM.UI.RefinementstationMenuMapper <>4__this30 = this.<>4__this

		        Unity.Entities.EntityManager entityManager9 = <>4__this30.EntityManager

		        System.Boolean boolean9 = ProjectM.InventoryUtilities.TryGetInventory()

		        if (boolean9 == False)
                    goto INSN_182826755
                endif

		        System.Boolean boolean10 = ProjectM.InventoryUtilities.HasItemInInventory()

		        ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		        System.Boolean boolean11 = .TryGet<ProjectM.ManagedItemData>()

		        if (boolean11 == False)
                    goto INSN_18282673E
                endif
		        ProjectM.UI.RefinementstationMenuMapper <>4__this31 = this.<>4__this
		        System.Collections.Generic.List`1<CostData> _RecipeRequirements2 = <>4__this31._RecipeRequirements
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        _RecipeRequirements2.Add()

		        INSN_18282673E:
		        local4 += 1

		        INSN_182826755:
		        ProjectM.UI.RefinementstationMenuMapper <>4__this32 = this.<>4__this
		        ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu8 = <>4__this32._RefinementstationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip2 = _RefinementstationSubMenu8.FakeTooltip
		        UnityEngine.RectTransform tooltipAnchor_Recipes2 = _RefinementstationSubMenu8.TooltipAnchor_Recipes

		        UnityEngine.Vector3 position3 = <>4__this32.position
		        ProjectM.UI.RefinementstationMenuMapper <>4__this33 = this.<>4__this
		        System.Collections.Generic.List`1<CostData> _RecipeRequirements3 = <>4__this33._RecipeRequirements
		        System.Single single = position3.z
		          = tooltipAnchor_Recipes2.
		    endif
            
		    ProjectM.UI.RefinementstationMenuMapper <>4__this34 = this.<>4__this
		    ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu9 = <>4__this34._RefinementstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = _RefinementstationSubMenu9.OutputInventorySelectionGroup

		    System.Boolean boolean12 = outputInventorySelectionGroup.TryGetHoveredEntry()

		    if (boolean12 == False)
                goto INSN_182826181
            endif
		      = boolean12.

		    System.Boolean boolean13 = outputInventorySelectionGroup.TryGetValue()

		    if (boolean13 == False)
                goto INSN_182826181
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys5 = menu.LocalizationKeys
		    ProjectM.UI.RefinementstationMenuMapper <>4__this35 = this.<>4__this
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys6 = menu.LocalizationKeys
		    ProjectM.UI.RefinementstationMenuMapper <>4__this36 = this.<>4__this
		    System.Int64 local182 = 0x80000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    if ( <= 1)
                goto INSN_182826A71
            endif
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys7 = menu.LocalizationKeys
		    ProjectM.UI.RefinementstationMenuMapper <>4__this37 = this.<>4__this
		    System.Int64 local187 = 0x10000000

		    ProjectM.UI.InputContextsCollection.AddActionToCache()

		    INSN_182826A71:
		    ProjectM.UI.RefinementstationMenuMapper <>4__this38 = this.<>4__this
		    ulong local189 = 0

		    Unity.Entities.EntityManager entityManager10 = <>4__this38.EntityManager
		      = local189.

		    <>4__this38..ctor(local189) //(T value)

		    System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable2 = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		    ProjectM.UI.RefinementstationMenuMapper <>4__this39 = this.<>4__this
		      = nullable2.
		    ProjectM.UI.RefinementstationSubMenu _RefinementstationSubMenu10 = <>4__this39._RefinementstationSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip3 = _RefinementstationSubMenu10.FakeTooltip
		    UnityEngine.Transform tooltipAnchor2 = _RefinementstationSubMenu10.TooltipAnchor

		    UnityEngine.Vector3 position4 = <>4__this39.position
		      = position4.

		    <>4__this39..ctor(localPlayer) //(T value)
		      = localPlayer.

		    <>4__this39..ctor(localPlayer) //(T value)
		    ulong local202 = 0
		    ulong local203 = 0
		    Unity.Entities.EntityDataAccess* local204 = entityManager10.m_EntityDataAccess

		    INSN_182826C90:
		      = local203.
		      = local202.

		    local203..ctor(localPlayer) //(T value)


