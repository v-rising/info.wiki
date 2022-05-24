Type: <>c__DisplayClass10_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper/<>c__DisplayClass10_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper/<>c__DisplayClass10_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.CharacterCraftingSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local7 = 0
		System.Int32 88 = 88
		ulong local10 = 0
		ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this = this.<>4__this
		System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data> _RecipesDatas = <>4__this._RecipesDatas

		_RecipesDatas.Clear()
		ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this2 = this.<>4__this

		.Clear()
		ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager
		Unity.Entities.Entity progressionEntity = this.progressionEntity

		System.Boolean boolean = .HasComponent<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this4.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer = .GetBuffer<ProjectM.UnlockedRecipeElement>()
		    ulong local25 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.UnlockedRecipeElement item = .Item

		        if (item != 0)
		            ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this5 = this.<>4__this
		            ProjectM.PrefabGUID local29 = item.UnlockedRecipe

		            System.Boolean boolean2 = .Add(local29) //(T item)
		        endif
                
		        local25 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager entityManager3 = <>4__this6.EntityManager
		    Unity.Entities.Entity localUser = this.localUser

		    System.Boolean boolean3 = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(localUser) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_180593C59
            endif
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager entityManager4 = <>4__this7.EntityManager
		    Unity.Entities.Entity localPlayer = this.localPlayer

		    System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory(entityManager4, localPlayer, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		    if (boolean4 == False)
                goto INSN_180593C59
            endif

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		    System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager entityManager5 = <>4__this8.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer2 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager entityManager6 = <>4__this9.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer3 = .GetBuffer<ProjectM.WorkstationRecipesBuffer>()
		    ulong local61 = 0
		    ulong local62 = 0

		    System.Int32 length3 = .Length

		    if (local61 >= length3)
                goto INSN_180593C51
            endif

		    ProjectM.WorkstationRecipesBuffer item2 = .Item
		    ProjectM.PrefabGUID local65 = item2.RecipeGuid
		    ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = gameDataSystem.<RecipeHashLookupMap>k__BackingField
		    System.Int32 local68 = local65.GuidHash

		    System.Boolean boolean5 = .TryGetValue(local68, local3) //(TKey key, TValue& item)

		    if (boolean5 == False)
                goto INSN_180593C46
            endif
		    ulong local70 = 0
		    ulong local71 = 0

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		    ulong local74 = 0

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_18059318D
            endif

		    ProjectM.RecipeOutputBuffer item4 = .Item
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this10 = this.<>4__this
		    ProjectM.GameDataSystem _GameDataSystem = <>4__this10._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		    ProjectM.PrefabGUID local81 = item4.Guid

		    System.Boolean boolean6 = .TryGet<ProjectM.ManagedItemData>(local81, local7) //(PrefabGUID prefabGUID, T& component)

		    if (boolean6 == False)
                goto INSN_18059316F
            endif
		    ulong local84 = 0

		    System.Boolean boolean7 = UnityEngine.Object.op_Equality(local70, local84) //(Object x, Object y)

		    if (boolean7 == False)
                goto INSN_18059316F
            endif
		      = local7.
		      = local7.

		    INSN_18059316F:
		    local74 += 1

		    System.Int32 length5 = .Length

		    INSN_18059318D:
		    ulong local88 = 0
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this11 = this.<>4__this

		    Unity.Entities.EntityManager entityManager7 = <>4__this11.EntityManager

		    System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean8 == False)
                goto INSN_180593401
            endif

		    System.Int32 length6 = .Length

		    if (length6 != 1)
                goto INSN_180593401
            endif
		    ulong local95 = 0

		    ProjectM.RecipeOutputBuffer item5 = .Item
		    ProjectM.PrefabGUID local97 = item5.Guid

		    Unity.Entities.Entity item6 = .Item
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this12 = this.<>4__this

		    Unity.Entities.EntityManager entityManager8 = <>4__this12.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>(entityManager8, item6, local7) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean9 == False)
                goto INSN_180593401
            endif

		    ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		    System.Int32 version = equipmentEntity._Entity.Version

		    System.Boolean boolean10 = .TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean10 == False)
                goto INSN_1805933F6
            endif
		    ulong local108 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local108, local7) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData == 0)
                goto INSN_1805933F6
            endif
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this13 = this.<>4__this

		    Unity.Entities.EntityManager entityManager9 = <>4__this13.EntityManager

		    System.Nullable`1<ProjectM.UI.ItemLevel> nullable = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		      = nullable.
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this14 = this.<>4__this

		    Unity.Entities.EntityManager entityManager10 = <>4__this14.EntityManager

		    System.Nullable`1<ProjectM.UI.ItemLevel> nullable2 = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		      = nullable2.

		    if ( == local88)
                goto INSN_180593401
            endif

		    if (nullable2 == local88)
                goto INSN_180593401
            endif

		    ProjectM.UI.ItemLevel value = .Value

		    ProjectM.UI.ItemLevel value2 = .Value

		    if (constant161 > )
                goto INSN_1805934D8
            endif

		    ProjectM.UI.ItemLevel value3 = .Value

		    ProjectM.UI.ItemLevel value4 = .Value

		    if (constant166 <= )
                goto INSN_180593401
            endif

		    INSN_1805933F6:
		    System.Int64 local125 = 1

		    INSN_180593401:
		    ulong local126 = 0

		    ProjectM.RecipeOutputBuffer item7 = .Item
		    ProjectM.PrefabGUID local128 = item7.Guid

		    Unity.Entities.Entity item8 = .Item
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this15 = this.<>4__this

		    Unity.Entities.EntityManager entityManager11 = <>4__this15.EntityManager

		    System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.WeaponLevelSource>()

		    if (boolean11 != False)
                goto INSN_1805934EC
            endif
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this16 = this.<>4__this

		    Unity.Entities.EntityManager entityManager12 = <>4__this16.EntityManager

		    System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.ArmorLevelSource>(entityManager12, item8, local7) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean12 != False)
                goto INSN_1805934E3
            endif
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this17 = this.<>4__this

		    Unity.Entities.EntityManager entityManager13 = <>4__this17.EntityManager

		    System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellLevelSource>(entityManager13, item8, local7) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean13 == False)
                goto INSN_1805934FD
            endif

		    INSN_1805934D8:

		    INSN_1805934E3:

		    INSN_1805934EC:

		    INSN_1805934FD:
		    System.Single local143 = local6 / 100

		    if (menu != 0)
                goto INSN_180593698
            endif
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this18 = this.<>4__this

		    Unity.Entities.EntityManager entityManager14 = <>4__this18.EntityManager
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this19 = this.<>4__this
		    ProjectM.ProgressionDependencySystem _ProgressionDependencySystem = <>4__this19._ProgressionDependencySystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> _Dependencies = _ProgressionDependencySystem._Dependencies
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this19._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    System.Boolean boolean14 = ProjectM.ProgressionUtility.AlwaysUnlocked(local3, entityManager14, _Dependencies, _PrefabGuidToEntityMap) //(RecipeData& recipeData, EntityManager entityManager, NativeHashMap`2 progressionDependencyMap, NativeHashMap`2 prefabLookupMap)
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this20 = this.<>4__this

		    if (boolean14 != False)
                goto INSN_1805935F2
            endif
		    System.Int32 local155 = local65.GuidHash

		    System.Boolean boolean15 = .Contains(local155) //(T item)

		    INSN_1805935F2:

		    Unity.Entities.EntityManager entityManager15 = .EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    System.UInt64 platformId = componentData.PlatformId
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this21 = this.<>4__this
		    ProjectM.ProgressionDependencySystem _ProgressionDependencySystem2 = <>4__this21._ProgressionDependencySystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> _UserContentDependencies = _ProgressionDependencySystem2._UserContentDependencies

		    System.Boolean boolean16 = ProjectM.ProgressionUtility.UserOwnsRequiredContent()
		    boolean15 = boolean16

		    INSN_180593698:
		    System.Int64 local167 = 1
		    System.Int32 local170 = local65.GuidHash

		    System.Boolean boolean17 = ProjectM.WorkstationUtils.TryFindQueuedCraftAction()

		    if (local167 != 0)
                goto INSN_1805936D6
            endif

		    if (boolean17 == False)
                goto INSN_180593C3E
            endif

		    INSN_1805936D6:
		    System.Int32 local174 = local65.GuidHash

		    System.Int32 typeAmount = ProjectM.WorkstationUtils.GetTypeAmount()

		    System.Int32 queueSpot = ProjectM.WorkstationUtils.GetQueueSpot()
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this22 = this.<>4__this
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> _CachedRecipeRequirements = <>4__this22._CachedRecipeRequirements

		    System.Boolean boolean18 = _CachedRecipeRequirements.TryGetValue(local61, local7) //(TKey key, TValue& value)

		    if (boolean18 != False)
                goto INSN_180593798
            endif
		    System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		    list..ctor()
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this23 = this.<>4__this
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> _CachedRecipeRequirements2 = <>4__this23._CachedRecipeRequirements
		    throw new System.NullReferenceException()

		    INSN_180593798:

		    list.Clear()
		    ProjectM.UI.CharacterCraftingSubMenuMapper <>4__this24 = this.<>4__this

		    Unity.Entities.EntityManager entityManager16 = <>4__this24.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer4 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean19 = .MoveNext()

		    if (boolean19 == False)
                goto INSN_1805939BC
            endif

		    ProjectM.RecipeRequirementBuffer current = .Current
		    ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem2.ManagedDataRegistry
		    ProjectM.PrefabGUID local198 = current.Guid

		    System.Boolean boolean20 = .TryGet<ProjectM.ManagedItemData>(local198, local7) //(PrefabGUID prefabGUID, T& component)

		    if (boolean20 == False)
                goto INSN_180593830
            endif
		    ProjectM.PrefabGUID local201 = current.Guid
		    ProjectM.PrefabGUID local202 = current.Guid

		    System.Boolean boolean21 = ProjectM.InventoryUtilities.HasItemInInventory()
		    ulong local204 = 0
		      = local7.
		      = local7.

		    list.Add(local7) //(T item)

		    INSN_1805939BC:
		    local10 += 1
		    ulong local206 = 0

		    .Dispose()

		    if (local9 != 0)
                goto INSN_180593EFC
            endif

		    if (local10 == 0)
                goto INSN_180593A91
            endif
		    System.Int32 -1 = 4294967295

		    INSN_180593A91:
		    System.Boolean local209 =  == 0
		    System.Int32 88 = 88

		    if (local209 == False)
                goto INSN_180593B07
            endif

		    INSN_180593B07:
		    System.Boolean local215 =  == 1

		    local9.Add()

		    INSN_180593C3E:

		    INSN_180593C46:
		    local61 += 1

		    INSN_180593C51:

		    INSN_180593C59:


