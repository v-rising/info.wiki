Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity menuEntity, ProjectM.UI.WorkstationSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0
		ulong local9 = 0
		ulong local12 = 0
		System.Int32 88 = 88
		ulong local14 = 0
		ulong local15 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.WorkstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.WorkstationSubMenuMapper/WorkstationTarget componentData = .GetComponentData<ProjectM.UI.WorkstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		 += 24

		.Clear()

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity progressionEntity = this.progressionEntity

		System.Boolean boolean2 = .HasComponent<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1804B066C
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer = .GetBuffer<ProjectM.UnlockedRecipeElement>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1804B066C
        endif

		ProjectM.UnlockedRecipeElement item = .Item

		if (item == 0)
            goto INSN_1804B0652
        endif
		 += 24
		ProjectM.PrefabGUID local33 = item.UnlockedRecipe

		System.Boolean boolean3 = .Add(local33) //(T item)

		INSN_1804B0652:
		local3 += 1

		System.Int32 length2 = .Length

		INSN_1804B066C:

		Unity.Entities.EntityManager entityManager5 = .EntityManager
		Unity.Entities.Entity progressionEntity2 = this.progressionEntity

		System.Boolean boolean4 = .HasComponent<ProjectM.UnlockedBlueprintElement>(progressionEntity2) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1804B076F
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer2 = .GetBuffer<ProjectM.UnlockedBlueprintElement>()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1804B076F
        endif

		ProjectM.UnlockedBlueprintElement item2 = .Item

		if (item2 == 0)
            goto INSN_1804B0755
        endif
		 += 24

		ProjectM.UnlockedBlueprintElement item3 = .Item
		ProjectM.PrefabGUID local48 = item3.UnlockedBlueprint

		System.Boolean boolean5 = .Add(local48) //(T item)

		INSN_1804B0755:
		local3 += 1

		System.Int32 length4 = .Length

		INSN_1804B076F:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean6 = .Exists(local14) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1804B1EF3
        endif

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		System.Boolean boolean7 = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(local14) //(Entity entity)

		if (boolean7 == False)
            goto INSN_1804B1EF3
        endif

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		ProjectM.CastleWorkstation componentData2 = .GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.WorkstationLevel workstationLevel = componentData2.WorkstationLevel

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local14) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1804B0905
        endif

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData3.

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean9 == False)
            goto INSN_1804B0905
        endif

		System.Boolean isProcessing = .IsProcessing
		System.Int64 local73 = 1

		INSN_1804B0905:

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer3 = .GetBuffer<ProjectM.StationBonusBuffer>()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1804B0C93
        endif

		ProjectM.StationBonusBuffer item4 = .Item
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = gameDataSystem.<StationBonusLookupMap>k__BackingField
		ProjectM.PrefabGUID local82 = item4.StationBonusGuid

		System.Boolean boolean10 = .TryGetValue(local82, local6) //(TKey key, TValue& item)

		if (boolean10 == False)
            goto INSN_1804B0C75
        endif
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry

		System.Boolean boolean11 = .TryGet<ProjectM.ManagedStationBonusData>(local6, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean11 == False)
            goto INSN_1804B0C75
        endif

		if (local6 == 0)
            goto INSN_1804B0A4A
        endif

		if (local6 == 0)
            goto INSN_1804B0A3D
        endif

		if (local6 == 0)
            goto INSN_1804B0A30
        endif

		if (local6 != 1)
            goto INSN_1804B0A55
        endif

		INSN_1804B0A30:

		INSN_1804B0A3D:

		INSN_1804B0A4A:

		INSN_1804B0A55:
		ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys = menu.CastleFloorsLocalizationKeys

		ProjectM.UI.GameplayHelper.TryGetCastleFloorName(local6, castleFloorsLocalizationKeys, local4, local6) //(StationBonusRequirement requirement, CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, CastleFloorTypes matchingFloorType, Nullable`1& floorType)
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 127 = 127
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.

		local73.Add()

		INSN_1804B0C75:
		local3 += 1

		System.Int32 length6 = .Length

		INSN_1804B0C93:

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer4 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		ProjectM.StationServants componentData4 = .GetComponentData<ProjectM.StationServants>(local14) //(Entity entity)

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer5 = .GetBuffer<ProjectM.WorkstationRecipesBuffer>()
		ulong local109 = 0

		System.Int32 length7 = .Length

		if (local3 >= length7)
            goto INSN_1804B1D12
        endif

		ProjectM.WorkstationRecipesBuffer item5 = .Item
		ProjectM.PrefabGUID local112 = item5.RecipeGuid
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = gameDataSystem3.<RecipeHashLookupMap>k__BackingField
		System.Int32 local115 = local112.GuidHash

		System.Boolean boolean12 = .TryGetValue(local115, local9) //(TKey key, TValue& item)

		if (boolean12 == False)
            goto INSN_1804B1D02
        endif

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer6 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1804B0EFB
        endif

		ProjectM.RecipeOutputBuffer item6 = .Item
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ManagedDataRegistry managedDataRegistry2 = .ManagedDataRegistry
		ProjectM.PrefabGUID local125 = item6.Guid

		System.Boolean boolean13 = .TryGet<ProjectM.ManagedItemData>(local125, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean13 == False)
            goto INSN_1804B1D02
        endif
		local3 += 1

		System.Int32 length9 = .Length

		INSN_1804B0EFB:
		ulong local129 = 0

		ProjectM.RecipeOutputBuffer item7 = .Item
		ProjectM.PrefabGUID local131 = item7.Guid

		Unity.Entities.Entity item8 = .Item

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.WeaponLevelSource>(entityManager18, item8, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean14 != False)
            goto INSN_1804B0FDE
        endif

		Unity.Entities.EntityManager entityManager19 = .EntityManager

		System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.ArmorLevelSource>(entityManager19, item8, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean15 != False)
            goto INSN_1804B0FD3
        endif

		Unity.Entities.EntityManager entityManager20 = .EntityManager

		System.Boolean boolean16 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellLevelSource>(entityManager20, item8, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean16 == False)
            goto INSN_1804B0FED
        endif

		INSN_1804B0FD3:

		INSN_1804B0FDE:

		INSN_1804B0FED:

		Unity.Entities.EntityManager entityManager21 = .EntityManager

		System.Boolean boolean17 = .HasComponent<ProjectM.ProgressionBookRecipeElement>(item8) //(Entity entity)

		if (boolean17 == False)
            goto INSN_1804B1172
        endif

		Unity.Entities.EntityManager entityManager22 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer7 = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()

		Unity.Entities.EntityManager entityManager23 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer8 = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()

		System.Int32 length10 = .Length

		if (length10 <= 0)
            goto INSN_1804B1113
        endif
		 += 24
		ulong local154 = 0

		ProjectM.ProgressionBookRecipeElement item9 = .Item
		ProjectM.PrefabGUID local156 = item9.Recipe

		System.Boolean boolean18 = .Contains(local156) //(T item)

		INSN_1804B1113:

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_1804B1172
        endif
		 += 24
		ulong local159 = 0

		ProjectM.ProgressionBookBlueprintElement item10 = .Item
		ProjectM.PrefabGUID local161 = item10.Blueprint

		System.Boolean boolean19 = .Contains(local161) //(T item)
		System.Boolean local163 = constant338 != 0

		INSN_1804B1172:

		if ( != 0)
            goto INSN_1804B1317
        endif

		Unity.Entities.EntityManager entityManager24 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean20 = ProjectM.ProgressionUtility.AlwaysUnlocked()

		if (boolean20 != False)
            goto INSN_1804B1255
        endif
		 += 24
		System.Int32 local167 = local112.GuidHash

		System.Boolean boolean21 = .Contains(local167) //(T item)

		INSN_1804B1255:

		Unity.Entities.EntityManager entityManager25 = .EntityManager

		ProjectM.Network.User componentData5 = .GetComponentData<ProjectM.Network.User>()
		System.UInt64 platformId = componentData5.PlatformId
		System.Byte byte0002 = componentData5.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = componentData5.CharacterName.bytes.offset0032.byte0002
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean22 = ProjectM.ProgressionUtility.UserOwnsRequiredContent()
		boolean21 = boolean22

		INSN_1804B1317:
		System.Int64 local178 = 1
		System.Int32 local180 = local112.GuidHash

		System.Boolean boolean23 = ProjectM.WorkstationUtils.TryFindQueuedCraftAction()

		if (local178 != 0)
            goto INSN_1804B1357
        endif

		if (boolean23 == False)
            goto INSN_1804B1D02
        endif

		INSN_1804B1357:
		System.Int32 local184 = local112.GuidHash

		System.Int32 typeAmount = ProjectM.WorkstationUtils.GetTypeAmount()

		System.Int32 queueSpot = ProjectM.WorkstationUtils.GetQueueSpot()

		System.Boolean boolean24 = .TryGetValue(local3, local3) //(TKey key, TValue& value)

		if (boolean24 != False)
            goto INSN_1804B1427
        endif
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		throw new System.NullReferenceException()

		INSN_1804B1427:

		list.Clear()
		ProjectM.GameDataSystem gameDataSystem4 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap2 = gameDataSystem4.<StationBonusLookupMap>k__BackingField

		System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()

		Unity.Entities.EntityManager entityManager26 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer9 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean25 = .MoveNext()

		if (boolean25 == False)
            goto INSN_1804B16E2
        endif

		ProjectM.RecipeRequirementBuffer current = .Current
		ProjectM.GameDataSystem gameDataSystem5 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry3 = gameDataSystem5.ManagedDataRegistry
		ProjectM.PrefabGUID local206 = current.Guid

		System.Boolean boolean26 = .TryGet<ProjectM.ManagedItemData>(local206, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean26 == False)
            goto INSN_1804B1520
        endif

		Unity.Entities.EntityManager entityManager27 = .EntityManager
		ProjectM.PrefabGUID local211 = current.Guid

		System.Boolean boolean27 = ProjectM.InventoryUtilities.HasItemInInventory2()
		ulong local214 = 0
		  = local3.
		  = local3.

		list.Add(local3) //(T item)

		INSN_1804B16E2:
		local3 += 1
		ulong local217 = 0
		ulong local218 = 0

		.Dispose()

		if (local3 != 0)
            goto INSN_1804B25DE
        endif

		if (local3 == 0)
            goto INSN_1804B17CE
        endif
		System.Int32 -1 = 4294967295

		INSN_1804B17CE:
		System.Boolean local221 = local3 == 0

		if (local3 != 0)
            goto INSN_1804B17F9
        endif

		INSN_1804B17F9:
		  = local9.

		System.Single progressSpeedMultiplier = .GetProgressSpeedMultiplier()

		ProjectM.ManagedDataRegistry managedDataRegistry4 = .ManagedDataRegistry
		ulong local225 = 0

		ProjectM.RecipeOutputBuffer item11 = .Item
		ProjectM.PrefabGUID local227 = item11.Guid

		System.Boolean boolean28 = .TryGet<ProjectM.ManagedItemData>(local227, local3) //(PrefabGUID prefabGUID, T& component)

		Unity.Entities.EntityManager entityManager28 = .EntityManager

		System.Boolean boolean29 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		if (boolean29 == False)
            goto INSN_1804B1B39
        endif

		System.Int32 length12 = .Length

		if (length12 != 1)
            goto INSN_1804B1B39
        endif
		ulong local233 = 0

		ProjectM.RecipeOutputBuffer item12 = .Item
		ProjectM.PrefabGUID local235 = item12.Guid

		Unity.Entities.Entity item13 = .Item

		Unity.Entities.EntityManager entityManager29 = .EntityManager

		System.Boolean boolean30 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>(entityManager29, item13, local12) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean30 == False)
            goto INSN_1804B1B34
        endif

		ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		System.Int32 version = equipmentEntity._Entity.Version

		System.Boolean boolean31 = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean31 == False)
            goto INSN_1804B1BA5
        endif
		ulong local245 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local245, local3) //(Int32 culture, Boolean bUseUserOverride)

		[instruction error - managed method being called is null]

		if (cultureData == 0)
            goto INSN_1804B1BA5
        endif

		Unity.Entities.EntityManager entityManager30 = local3.EntityManager

		System.Nullable`1<ProjectM.UI.ItemLevel> nullable = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		  = nullable.

		Unity.Entities.EntityManager entityManager31 = .EntityManager
		ulong local254 = 0

		System.Nullable`1<ProjectM.UI.ItemLevel> nullable2 = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		  = nullable2.

		if ( == 0)
            goto INSN_1804B1B34
        endif

		if (nullable2 == 0)
            goto INSN_1804B1B34
        endif

		ProjectM.UI.ItemLevel value = .Value

		ProjectM.UI.ItemLevel value2 = .Value

		if (constant489 > )
            goto INSN_1804B1B2E
        endif

		ProjectM.UI.ItemLevel value3 = .Value

		ProjectM.UI.ItemLevel value4 = .Value

		if (constant494 <= )
            goto INSN_1804B1B39
        endif

		INSN_1804B1B2E:

		INSN_1804B1B34:

		INSN_1804B1B39:
		  = value4.
		System.Int32 88 = 88
		  = local3.

		if (local221 == False)
            goto INSN_1804B1BAD
        endif

		INSN_1804B1BA5:
		System.Int64 local264 = 1

		INSN_1804B1BAD:
		  = local3.
		System.Boolean local268 = local264 == 1

		local3.Add()

		INSN_1804B1D02:
		local3 += 1

		INSN_1804B1D12:

		if (local3 == 0)
            goto INSN_1804B1E3D
        endif

		if (local3 == 0)
            goto INSN_1804B1DD5
        endif

		if (local9 == 1)
            goto INSN_1804B1D6A
        endif

		UnityEngine.GameObject gameObject = local9.gameObject
		ulong local273 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local273) //(GameObject gameObject, Boolean isActive)

		INSN_1804B1D6A:

		UnityEngine.GameObject gameObject2 = gameObject.gameObject
		System.Int64 local277 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local277) //(GameObject gameObject, Boolean isActive)

		gameObject2.Set()

		INSN_1804B1DD5:

		UnityEngine.GameObject gameObject3 = gameObject2.gameObject
		System.Int64 local282 = 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local282) //(GameObject gameObject, Boolean isActive)

		gameObject3.Set()

		INSN_1804B1E3D:

		UnityEngine.GameObject gameObject4 = gameObject3.gameObject
		System.Int64 local287 = 1

		StunShared.UI.UIHelper.SetActive(gameObject4, local287) //(GameObject gameObject, Boolean isActive)

		gameObject4.Set()
		ulong local289 = 0

		gameObject4.SetColor()

		Unity.Entities.EntityManager entityManager32 = gameObject4.EntityManager
		  = local254.

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager32, local14, local289, local254) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)

		INSN_1804B1EF3:

		Unity.Entities.EntityManager entityManager33 = entityManager32.EntityManager

		System.Boolean boolean32 = .HasComponent<ProjectM.CharacterHUD>(local14) //(Entity entity)

		if (boolean32 != False)
            goto INSN_1804B217B
        endif

		Unity.Entities.EntityManager entityManager34 = .EntityManager

		System.Boolean boolean33 = .HasComponent<ProjectM.BlueprintData>(local14) //(Entity entity)

		if (boolean33 == False)
            goto INSN_1804B221B
        endif

		Unity.Entities.EntityManager entityManager35 = .EntityManager

		ProjectM.BlueprintData componentData6 = .GetComponentData<ProjectM.BlueprintData>()
		ProjectM.SequenceGUID invalidPlaceSequence = componentData6.InvalidPlaceSequence
		ProjectM.SequenceGUID dismantledSequence = componentData6.DismantledSequence
		System.Boolean requiresSuccessfullPathfinding = componentData6.RequiresSuccessfullPathfinding

		ProjectM.ManagedDataRegistry managedDataRegistry5 = .ManagedDataRegistry

		System.Boolean boolean34 = .TryGet<ProjectM.ManagedBlueprintData>()

		if (boolean34 == False)
            goto INSN_1804B215D
        endif
		  = boolean34.

		System.Boolean boolean35 = .TryGetValue()

		if (boolean35 == False)
            goto INSN_1804B215D
        endif
		  = local3.

		.Set()

		UnityEngine.GameObject gameObject5 = .gameObject
		System.Int64 local313 = 1

		StunShared.UI.UIHelper.SetActive(gameObject5, local313) //(GameObject gameObject, Boolean isActive)

		Unity.Entities.EntityManager entityManager36 = gameObject5.EntityManager
		System.Int32 32 = 32

		StunLocalization.LocalizedString localizedString = .Build()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		.Set()

		INSN_1804B215D:

		INSN_1804B217B:

		Unity.Entities.EntityManager entityManager37 = .EntityManager

		ProjectM.CharacterHUD componentData7 = .GetComponentData<ProjectM.CharacterHUD>()
		System.Byte byte0058 = componentData7.Name.bytes.byte0058
		System.Int32 int32 = componentData7.LocalizedName._b

		.Set()

		UnityEngine.GameObject gameObject6 = .gameObject
		ulong local330 = 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local330) //(GameObject gameObject, Boolean isActive)

		INSN_1804B221B:
		  = gameObject6.
		  = gameObject6.
		System.Boolean local331 = constant549 <= 0

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		gameObject6.Set()
		  = gameObject6.
		System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data> <>9__13_1 = ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9__13_1

		if (<>9__13_1 != 0)
            goto INSN_1804B2336
        endif
		ProjectM.UI.WorkstationSubMenuMapper/<>c <>c = ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9
		System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data> comparison = new System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data>()

		comparison..ctor(<>c, {'<OnUpdate>b__13_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9 = comparison

		INSN_1804B2336:

		local14.Sort(comparison) //(Comparison`1 comparison)
		System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data> <>9__13_2 = ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9__13_2

		if (<>9__13_2 != 0)
            goto INSN_1804B2402
        endif
		ProjectM.UI.WorkstationSubMenuMapper/<>c <>c2 = ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9
		System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data> comparison2 = new System.Comparison`1<WorkstationRecipeGridSelectionEntry/Data>()

		comparison2..ctor(<>c2, {'<OnUpdate>b__13_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.WorkstationSubMenuMapper/<>c.<>9 = comparison2

		INSN_1804B2402:

		local14.Sort(comparison2) //(Comparison`1 comparison)
		  = comparison2.

		local14.Refresh()
		  = comparison2.

		local14.Refresh()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.WorkstationSubMenuMapper/<>c__DisplayClass13_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity progressionEntity = displayClass.progressionEntity
		this.progressionEntity = progressionEntity
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = displayClass.localUser
		this.localUser = localUser
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.WorkstationSubMenuMapper/<>c__DisplayClass13_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity progressionEntity = this.progressionEntity
		displayClass.progressionEntity = progressionEntity
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = this.localUser
		displayClass.localUser = localUser
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.WorkstationSubMenu workstationSubMenu = .For(entity) //(Entity entity)

		ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_menuEntity = runtimes.runtime_menuEntity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.WorkstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.WorkstationSubMenuMapper componentSystem, ProjectM.UI.WorkstationSubMenuMapper/<>c__DisplayClass13_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity progressionEntity = displayClass.progressionEntity
		this.progressionEntity = progressionEntity
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = displayClass.localUser
		this.localUser = localUser
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return


