Type: ProjectM.UI.GameplayHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetSalvageInfo:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01268FE0
		Ram Offset 0x181269be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: item
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 4:
			Name: salvageList
			Type: System.Collections.Generic.List`1<CostData>
			Default Value: 
		Parameter 5:
			Name: isSalvageable
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: hasDurability
			Type: System.Boolean
			Default Value: 
	Method: TryGetRequirements:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.List`1<CostData>
		File Offset 0x0126CCE0
		Ram Offset 0x18126d8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: cachedRecipeRequirements
			Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID, System.Collections.Generic.List`1<CostData>>
			Default Value: 
		Parameter 5:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 6:
			Name: entry
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 7:
			Name: entryPrefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetRepairCost:
		Accessibility: Assembly
		Return Type: System.Nullable`1<ProjectM.UI.RepairCost>
		File Offset 0x0126C710
		Ram Offset 0x18126d310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: durabilityInfo
			Type: System.Nullable`1<ProjectM.UI.DurabilityInfo>
			Default Value: 
		Parameter 2:
			Name: cachedRepairCosts
			Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID, System.Collections.Generic.List`1<CostData>>
			Default Value: 
		Parameter 3:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 4:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 5:
			Name: entry
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 6:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 7:
			Name: entity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: recipeData
			Type: System.Nullable`1<ProjectM.RecipeData>
			Default Value: 
		Parameter 9:
			Name: container
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
	Method: RelicAlreadyExist:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01269AF0
		Ram Offset 0x18126a6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: relicType
			Type: ProjectM.Shared.RelicType
			Default Value: 
	Method: AffordToRepair:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01268950
		Ram Offset 0x181269550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 5:
			Name: additionalContainer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetDurability:
		Accessibility: Assembly
		Return Type: System.Nullable`1<ProjectM.UI.DurabilityInfo>
		File Offset 0x0126AC80
		Ram Offset 0x18126b880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: entry
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: entity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
	Method: TryGetCastleFloorName:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0126A6E0
		Ram Offset 0x18126b2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirement
			Type: ProjectM.StationBonusRequirement
			Default Value: 
		Parameter 1:
			Name: castleFloorsLocalizationKeys
			Type: ProjectM.UI.CastleFloorsLocalizationKeys
			Default Value: 
		Parameter 2:
			Name: matchingFloorType
			Type: ProjectM.CastleBuilding.CastleFloorTypes
			Default Value: 
		Parameter 3:
			Name: floorType
			Type: System.Nullable`1<StunLocalization.LocalizationKey>
			Default Value: 
	Method: TryGetBlueprintTypeName:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x0126A530
		Ram Offset 0x18126b130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.BlueprintType
			Default Value: 
		Parameter 1:
			Name: blueprintTypeLocalizationKeys
			Type: ProjectM.UI.BlueprintTypeLocalizationKeys
			Default Value: 
	Method: TryGetBloodPotionInfo:
		Accessibility: Assembly
		Return Type: System.Nullable`1<ProjectM.UI.BloodPotionInfo>
		File Offset 0x0126A370
		Ram Offset 0x18126af70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: item
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: TryGetBloodBuffInfo:
		Accessibility: Assembly
		Return Type: System.Nullable`1<ProjectM.UI.BloodBuffInfo>
		File Offset 0x01269E30
		Ram Offset 0x18126aa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: TryGetAsVBloodFromItemName:
		Accessibility: Public
		Return Type: System.Nullable`1<StunLocalization.LocalizationKey>
		File Offset 0x01269CB0
		Ram Offset 0x18126a8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetConsumableTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0126A8F0
		Ram Offset 0x18126b4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: consumableDesc
			Type: System.String
			Default Value: 
	Method: TryGetUnlockInfo:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.UI.UnlockInfo>
		File Offset 0x0126DAA0
		Ram Offset 0x18126e6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetItemName:
		Accessibility: Assembly
		Return Type: ProjectM.AssetGuid
		File Offset 0x0126B250
		Ram Offset 0x18126be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetStatsInfo:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.UI.StatsInfo>
		File Offset 0x0126D390
		Ram Offset 0x18126df90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: AddOrMergeStatEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012686C0
		Ram Offset 0x1812692c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statsList
			Type: System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid, System.Single>>
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: digits
			Type: System.Int32
			Default Value: 1
		Parameter 4:
			Name: modifier
			Type: System.Single
			Default Value: 1
	Method: ShouldMerge:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01269BC0
		Ram Offset 0x18126a7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statsList
			Type: System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid, System.Single>>
			Default Value: 
		Parameter 1:
			Name: assetGuid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: TryGetItemSet:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.UI.ItemSetInfo>
		File Offset 0x0126B680
		Ram Offset 0x18126c280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAvaragePlayerLevel:
		Accessibility: Assembly
		Return Type: System.Single
		File Offset 0x01268C20
		Ram Offset 0x181269820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipment
			Type: ProjectM.Equipment
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Assembly
		Return Type: Unity.Entities.Entity
		File Offset 0x01268E80
		Ram Offset 0x181269a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayerQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: HasBuff:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01269870
		Ram Offset 0x18126a470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buff
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetItemLevel:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.UI.ItemLevel>
		File Offset 0x0126AF90
		Ram Offset 0x18126bb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetItemLevel:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.UI.ItemLevel>
		File Offset 0x0126AE60
		Ram Offset 0x18126ba60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x01268D10
		Ram Offset 0x181269910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetArmorSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x01268B70
		Ram Offset 0x181269770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetWeaponSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x012697E0
		Ram Offset 0x18126a3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetCloakSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x01268C90
		Ram Offset 0x181269890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetHeadSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x01268E00
		Ram Offset 0x181269a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetGrimoireSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x01268D80
		Ram Offset 0x181269980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
