Type: <>c__DisplayClass18_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass18_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationMenuMapper/<>c__DisplayClass18_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.UnitSpawnerstationMenu menu)
		ulong local4 = 0
		System.Int32 96 = 96
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this = this.<>4__this
		System.Collections.Generic.List`1<InputContextEntry/Data> _UnitSpawnerStationContextEntriesCache = <>4__this._UnitSpawnerStationContextEntriesCache

		_UnitSpawnerStationContextEntriesCache.Clear()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this2 = this.<>4__this

		Unity.Entities.World world = <>4__this2.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this3 = this.<>4__this

		Unity.Entities.World world2 = <>4__this3.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this4 = this.<>4__this

		Unity.Entities.Entity localPlayer = <>4__this4.GetLocalPlayer()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this5 = this.<>4__this

		Unity.Entities.Entity localUser = <>4__this5.GetLocalUser()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this6 = this.<>4__this
		ProjectM.UI.InventorySubMenu _InventorySubMenu = <>4__this6._InventorySubMenu

		Unity.Entities.EntityManager entityManager = <>4__this6.EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys

		_InventorySubMenu.OnUpdateFromParent()
		ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this7 = this.<>4__this
		ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu = <>4__this7._UnitSpawnerstationSubMenu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = _UnitSpawnerstationSubMenu.InputInventorySelectionGroup

		System.Boolean boolean = inputInventorySelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = inputInventorySelectionGroup.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this8 = this.<>4__this
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this9 = this.<>4__this
		        System.Int64 local44 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this10 = this.<>4__this
		            System.Int64 local49 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this11 = this.<>4__this
		        ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu2 = <>4__this11._UnitSpawnerstationSubMenu
		        ProjectM.UI.FakeTooltip fakeTooltip = _UnitSpawnerstationSubMenu2.FakeTooltip
		        UnityEngine.Transform tooltipAnchor = _UnitSpawnerstationSubMenu2.TooltipAnchor

		        UnityEngine.Vector3 position = <>4__this11.position
		          = position.

		        <>4__this11..ctor(localPlayer) //(T value)
		          = localPlayer.

		        <>4__this11..ctor(localPlayer) //(T value)
		        ulong local59 = 0
		        ulong local60 = 0

		        System.Boolean boolean3 = fakeTooltip.SetTooltip()
		    endif
            
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this12 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu3 = <>4__this12._UnitSpawnerstationSubMenu

		    System.Boolean boolean4 = _UnitSpawnerstationSubMenu3.TryGetHoveredRecipeEntryItem()
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this13 = this.<>4__this

		    if (boolean4 != False)
                goto INSN_181895EA7
            endif
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu4 = <>4__this13._UnitSpawnerstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> recipesSelectionGroup = _UnitSpawnerstationSubMenu4.RecipesSelectionGroup

		    System.Boolean boolean5 = recipesSelectionGroup.TryGetHoveredEntry()

		    if (boolean5 == False)
                goto INSN_181896033
            endif
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this14 = this.<>4__this
		    ulong local74 = 0

		    Unity.Entities.EntityManager entityManager2 = <>4__this14.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this15 = this.<>4__this

		    ProjectM.CastleWorkstation componentData = <>4__this14.GetComponentData<ProjectM.CastleWorkstation>(local74) //(Entity entity)
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this16 = this.<>4__this
		    ulong local81 = 0

		    Unity.Entities.EntityManager entityManager3 = <>4__this16.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this17 = this.<>4__this

		    ProjectM.UnitSpawnerstation componentData2 = <>4__this16.GetComponentData<ProjectM.UnitSpawnerstation>(local81) //(Entity entity)
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this18 = this.<>4__this
		    ulong local87 = 0

		    Unity.Entities.EntityManager entityManager4 = <>4__this18.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this19 = this.<>4__this

		    Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = <>4__this18.GetBuffer<ProjectM.StationBonusBuffer>(local87) //(Entity entity)
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this20 = this.<>4__this

		    Unity.Entities.EntityManager entityManager5 = <>4__this20.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this21 = this.<>4__this
		    Unity.Entities.Entity _Target = <>4__this21._Target

		    System.Boolean boolean6 = <>4__this20.HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(_Target) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_181895A28
            endif
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this22 = this.<>4__this
		    ulong local100 = 0

		    Unity.Entities.EntityManager entityManager6 = <>4__this22.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this23 = this.<>4__this

		    ProjectM.CastleBuilding.CastleHeartConnection componentData3 = <>4__this22.GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(local100) //(Entity entity)
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this24 = this.<>4__this
		      = componentData3.

		    Unity.Entities.EntityManager entityManager7 = <>4__this24.EntityManager

		    System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		    if (boolean7 == False)
                goto INSN_181895A28
            endif

		    System.Boolean isProcessing = entityManager7.IsProcessing

		    INSN_181895A28:

		    System.Single resourceRequirementsMultiplier = entityManager7.GetResourceRequirementsMultiplier()
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this25 = this.<>4__this
		    ulong local114 = 0

		    Unity.Entities.EntityManager entityManager8 = <>4__this25.EntityManager
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this26 = this.<>4__this

		    Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer2 = <>4__this25.GetBuffer<ProjectM.InventoryBuffer>(local114) //(Entity entity)
		    System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		    list..ctor()
		      = list.

		    TValue item = list.Item

		    Unity.Entities.DynamicBuffer`1<CostData> item2 = list.Item

		    Unity.Collections.NativeArray`1<CostData> nativeArray = list.AsNativeArray()

		    if (nativeArray <= 0)
                goto INSN_181895D07
            endif

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		    System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory()

		    ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		    System.Boolean boolean9 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean9 == False)
                goto INSN_181895CF3
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    list.Add()

		    INSN_181895CF3:
		    local4 += 1

		    INSN_181895D07:
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this27 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu5 = <>4__this27._UnitSpawnerstationSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _UnitSpawnerstationSubMenu5.FakeTooltip
		    UnityEngine.Transform tooltipAnchor2 = _UnitSpawnerstationSubMenu5.TooltipAnchor

		    UnityEngine.Vector3 position2 = <>4__this27.position
		      = <>4__this27.
		    System.Single single = position2.z

		    System.Boolean boolean10 = fakeTooltip2.SetTooltip()
		    System.Int64 local142 = 1

		    INSN_181895EA7:
		    LocalizedText repair = fakeTooltip2.Repair
		      = repair.
		      = repair.

		    UnityEngine.Vector3 position3 = fakeTooltip2.position

		    fakeTooltip2..ctor()
		    ulong local148 = 0
		    ulong local149 = 0
		    ulong local150 = 0

		    System.Boolean boolean11 = menu.SetTooltip()

		    INSN_181896033:
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this28 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu6 = <>4__this28._UnitSpawnerstationSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = _UnitSpawnerstationSubMenu6.BonusesSelectionGroup

		    System.Boolean boolean12 = bonusesSelectionGroup.TryGetHoveredEntry(local150) //(T& entry)

		    if (boolean12 == False)
                goto INSN_181896392
            endif
		    ulong local156 = 0
		      = local156.
		    StunLocalization.LocalizedKeyValue[] local157 = new StunLocalization.LocalizedKeyValue[1]

		    if ( == local4)
                goto INSN_18189610A
            endif
		    local142 += 224

		    T value = .Value

		    System.String string = StunLocalization.Localization.Get()

		    INSN_18189610A:

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    ulong local164 = 0
		    local157[0] = constant164
		    local157[0] = local165
		    local157[0] = local166
		    local157[0] = local167

		    System.Boolean boolean13 = .Set(local164, local157) //(LocalizationKey key, LocalizedKeyValue[] values)
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this29 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu7 = <>4__this29._UnitSpawnerstationSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip3 = _UnitSpawnerstationSubMenu7.FakeTooltip
		    UnityEngine.Transform tooltipAnchor3 = _UnitSpawnerstationSubMenu7.TooltipAnchor

		    UnityEngine.Vector3 position4 = <>4__this29.position
		    Unity.Entities.Entity _InventorySubMenuEntity = <>4__this29._InventorySubMenuEntity
		    ulong local177 = 0
		      = _InventorySubMenuEntity.
		    System.Single single2 = position4.z
		      = <>4__this29.

		    System.Boolean boolean14 = fakeTooltip3.SetTooltip()

		    INSN_181896392:

		    if (fakeTooltip3 != 0)
                goto INSN_1818963C1
            endif
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this30 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu8 = <>4__this30._UnitSpawnerstationSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip4 = _UnitSpawnerstationSubMenu8.FakeTooltip

		    fakeTooltip4.DisableTooltip()

		    INSN_1818963C1:
		    ProjectM.UI.UnitSpawnerstationMenuMapper <>4__this31 = this.<>4__this
		    ProjectM.UI.UnitSpawnerstationSubMenu _UnitSpawnerstationSubMenu9 = <>4__this31._UnitSpawnerstationSubMenu
		    ProjectM.UI.InputContextsCollection controllerInputContexts = _UnitSpawnerstationSubMenu9.ControllerInputContexts
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		    System.Collections.Generic.List`1<InputContextEntry/Data> _UnitSpawnerStationContextEntriesCache2 = <>4__this31._UnitSpawnerStationContextEntriesCache

		    entryGroup.RefreshEntries(_UnitSpawnerStationContextEntriesCache2) //(List`1 entryData)


