Type: ProjectM.UI.GameplayHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetSalvageInfo:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B894A0
		Ram Offset 0x182b8a6a0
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
		File Offset 0x02B8D1A0
		Ram Offset 0x182b8e3a0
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
		File Offset 0x02B8CBD0
		Ram Offset 0x182b8ddd0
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
		File Offset 0x02B89FB0
		Ram Offset 0x182b8b1b0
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
		File Offset 0x02B88E10
		Ram Offset 0x182b8a010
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
		File Offset 0x02B8B140
		Ram Offset 0x182b8c340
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
		File Offset 0x02B8ABA0
		Ram Offset 0x182b8bda0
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
		File Offset 0x02B8A9F0
		Ram Offset 0x182b8bbf0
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
		File Offset 0x02B8A830
		Ram Offset 0x182b8ba30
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
		File Offset 0x02B8A2F0
		Ram Offset 0x182b8b4f0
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
		File Offset 0x02B8A170
		Ram Offset 0x182b8b370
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
		File Offset 0x02B8ADB0
		Ram Offset 0x182b8bfb0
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
		File Offset 0x02B8DF60
		Ram Offset 0x182b8f160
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
		File Offset 0x02B8B710
		Ram Offset 0x182b8c910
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
		File Offset 0x02B8D850
		Ram Offset 0x182b8ea50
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
		File Offset 0x02B88B80
		Ram Offset 0x182b89d80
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
		File Offset 0x02B8A080
		Ram Offset 0x182b8b280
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
		File Offset 0x02B8BB40
		Ram Offset 0x182b8cd40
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
		File Offset 0x02B890E0
		Ram Offset 0x182b8a2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipment
			Type: ProjectM.Equipment
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Assembly
		Return Type: Unity.Entities.Entity
		File Offset 0x02B89340
		Ram Offset 0x182b8a540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayerQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: HasBuff:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02B89D30
		Ram Offset 0x182b8af30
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
		File Offset 0x02B8B450
		Ram Offset 0x182b8c650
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
		File Offset 0x02B8B320
		Ram Offset 0x182b8c520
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
		File Offset 0x02B891D0
		Ram Offset 0x182b8a3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetArmorSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x02B89030
		Ram Offset 0x182b8a230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetWeaponSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x02B89CA0
		Ram Offset 0x182b8aea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetCloakSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x02B89150
		Ram Offset 0x182b8a350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetHeadSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x02B892C0
		Ram Offset 0x182b8a4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: GetGrimoireSlotEquipmentType:
		Accessibility: Public
		Return Type: ProjectM.EquipmentType
		File Offset 0x02B89240
		Ram Offset 0x182b8a440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
