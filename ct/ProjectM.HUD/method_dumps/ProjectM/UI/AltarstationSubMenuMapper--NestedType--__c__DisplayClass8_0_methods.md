Type: <>c__DisplayClass8_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper/<>c__DisplayClass8_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper/<>c__DisplayClass8_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.AltarstationSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0
		ulong local9 = 0
		this.subMenu = menu

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.AltarstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.AltarstationSubMenuMapper/WorkstationTarget componentData = .GetComponentData<ProjectM.UI.AltarstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)
		    this.target = componentData
		else
		endif
        
		ulong local18 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local18) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181A5430D
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean3 == False)
            goto INSN_181A5430D
        endif

		System.Boolean isProcessing = .IsProcessing
		System.Int64 local29 = 1

		INSN_181A5430D:
		  = isProcessing.

		local29.Clear()
		  = local29.

		local29.Clear()
		  = local29.

		local29.Clear()
		  = local29.

		local29.Clear()
		ulong local30 = 0

		Unity.Entities.EntityManager entityManager6 = local29.EntityManager

		System.Boolean boolean4 = .Exists(local30) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181A54E04
        endif
		ulong local34 = 0

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean5 = ProjectM.InventoryUtilities.TryGetInventory(entityManager7, local34, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean5 == False)
            goto INSN_181A54E04
        endif

		Unity.Entities.EntityManager entityManager8 = entityManager7.EntityManager

		ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181A547B7
        endif

		ProjectM.StationBonusBuffer item = .Item
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = gameDataSystem.<StationBonusLookupMap>k__BackingField
		ProjectM.PrefabGUID local50 = item.StationBonusGuid

		System.Boolean boolean6 = .TryGetValue(local50, local6) //(TKey key, TValue& item)

		if (boolean6 == False)
            goto INSN_181A54795
        endif
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry

		System.Boolean boolean7 = .TryGet<ProjectM.ManagedStationBonusData>(local6, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean7 == False)
            goto INSN_181A54795
        endif

		if (local6 == 0)
            goto INSN_181A54581
        endif

		if (local6 == 0)
            goto INSN_181A54577
        endif

		if (local6 == 0)
            goto INSN_181A5456D
        endif

		if (local6 != 1)
            goto INSN_181A54589
        endif

		INSN_181A5456D:

		INSN_181A54577:

		INSN_181A54581:

		INSN_181A54589:
		ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys = menu.CastleFloorsLocalizationKeys

		ProjectM.UI.GameplayHelper.TryGetCastleFloorName(local6, castleFloorsLocalizationKeys, local6, local6) //(StationBonusRequirement requirement, CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, CastleFloorTypes matchingFloorType, Nullable`1& floorType)
		  = boolean7.
		System.Int32 127 = 127
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.

		.Add()

		INSN_181A54795:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181A547B7:
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.Altarstation>(local62) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181A54DC5
        endif
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap2 = gameDataSystem3.<StationBonusLookupMap>k__BackingField
		ulong local67 = 0

		System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AltarRequirementBuffer> buffer2 = .GetBuffer<ProjectM.AltarRequirementBuffer>()

		System.Boolean boolean9 = .RequirementsFulfilled()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181A54AA8
        endif

		ProjectM.AltarRequirementBuffer item2 = .Item
		ProjectM.GameDataSystem gameDataSystem4 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem4.<ItemHashLookupMap>k__BackingField
		ProjectM.PrefabGUID local79 = item2.ItemGuid

		System.Boolean boolean10 = .TryGetValue(local79, local9) //(TKey key, TValue& item)
		ProjectM.GameDataSystem gameDataSystem5 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem5.ManagedDataRegistry
		ulong local84 = 0
		ProjectM.PrefabGUID local85 = item2.ItemGuid

		ProjectM.ManagedItemData orDefault = .GetOrDefault<ProjectM.ManagedItemData>(local85, local84) //(PrefabGUID prefabGUID, T defaultValue)

		System.Int32 int32 = ProjectM.InventoryUtilities.ItemCount(local3, local9) //(NativeArray`1& inventory, PrefabGUID type)
		  = item2.
		ulong local89 = 0
		UnityEngine.Sprite icon = orDefault.Icon
		StunLocalization.LocalizationKey name = orDefault.Name

		item2.Add(local89) //(T item)
		local67 += 1

		System.Int32 length4 = .Length

		INSN_181A54AA8:

		Unity.Entities.EntityManager entityManager12 = .EntityManager
		Unity.Entities.Entity target = this.target

		System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Altarstation>(entityManager12, target, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean11 == False)
            goto INSN_181A54DC5
        endif
		  = boolean11.
		  = entityManager12.

		Unity.Entities.Entity item3 = .Item

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotBuff> buffer3 = .GetBuffer<ProjectM.ReplaceAbilityOnSlotBuff>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean12 = .MoveNext()

		if (boolean12 == False)
            goto INSN_181A54D66
        endif

		T current = .Current
		  = .

		Unity.Entities.Entity item4 = .Item

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		System.Boolean boolean13 = .HasComponent<ProjectM.AbilityTooltipData>(item4) //(Entity entity)

		if (boolean13 == False)
            goto INSN_181A54B90
        endif

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		ProjectM.AbilityTooltipData componentData4 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager15, item4) //(EntityManager manager, Entity entity)
		UnityEngine.Sprite icon2 = componentData4.Icon
		ulong local116 = 0
		UnityEngine.Sprite icon3 = componentData4.Icon
		StunLocalization.LocalizationKey name2 = componentData4.Name

		icon2.Add()

		INSN_181A54D66:

		.Dispose()

		if (local4 != 0)
            goto INSN_181A5517B
        endif

		INSN_181A54DC5:

		Unity.Entities.EntityManager entityManager16 = .EntityManager
		ulong local125 = 0

		ItemGridSelectionEntry.CreateInventorySlotDatas()

		INSN_181A54E04:

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		if (boolean14 != False)
            goto INSN_181A54E3D
        endif
		ulong local130 = 0

		[instruction error - managed method being called is null]

		INSN_181A54E3D:

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.Altarstation>()

		if (boolean15 == False)
            goto INSN_181A54F42
        endif

		..ctor(local4) //(T value)

		ProjectM.ManagedDataRegistry managedDataRegistry3 = .ManagedDataRegistry

		System.Boolean boolean16 = .TryGet<ProjectM.ManagedAltarstationData>()

		if (boolean16 == False)
            goto INSN_181A54F42
        endif
		  = local4.

		.Set()
		  = local4.

		.sprite = local4

		INSN_181A54F42:

		ProjectM.ManagedDataRegistry managedDataRegistry4 = .ManagedDataRegistry

		System.Boolean boolean17 = .TryGet<ProjectM.ManagedBlueprintData>()

		if (boolean17 == False)
            goto INSN_181A54FBC
        endif
		  = local4.

		.Set()

		INSN_181A54FBC:
		//UNKNOWN CLASS OFFSET READ HERE

		.Refresh()
		//UNKNOWN CLASS OFFSET READ HERE

		.Refresh()

		.Refresh()
		//UNKNOWN CLASS OFFSET READ HERE

		.Refresh()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Int64 local149 = 1

		.interactable = local149
		return
		throw new System.NullReferenceException()


