Type: ProjectM.EventHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.EventHelper/PrisonInteraction

	Method: TryMoveToInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048EF790
		Ram Offset 0x1848f0390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fromInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 2:
			Name: fromIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 4:
			Name: toIndex
			Type: System.Int32
			Default Value: 
	Method: TryMoveToInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048EF5D0
		Ram Offset 0x1848f01d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: fromIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: toIndex
			Type: System.Int32
			Default Value: -1
	Method: TryDropInventoryItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF280
		Ram Offset 0x1848efe80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 2:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: TryDropInventoryItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF1D0
		Ram Offset 0x1848efdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: TryTakeItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F06E0
		Ram Offset 0x1848f12e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SortAllItems:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EEEC0
		Ram Offset 0x1848efac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryMoveAllItems:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF500
		Ram Offset 0x1848f0100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySmartMergeItems:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0420
		Ram Offset 0x1848f1020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySplitItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F04F0
		Ram Offset 0x1848f10f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: targetInventory
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryRepairItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF8B0
		Ram Offset 0x1848f04b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: inventory
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryRepairEquippedItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF860
		Ram Offset 0x1848f0460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: TryDiscoverReserach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF150
		Ram Offset 0x1848efd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryUnlockResearch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F09B0
		Ram Offset 0x1848f15b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: researchId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: amount
			Type: System.Int32
			Default Value: 1
	Method: TryShareRefinement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0320
		Ram Offset 0x1848f0f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryShareUnitspawnerRecipes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F03A0
		Ram Offset 0x1848f0fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryInsertOrClaimBlood:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF360
		Ram Offset 0x1848eff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entryId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryCraftItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF0A0
		Ram Offset 0x1848efca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: recipeId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: amount
			Type: System.Int32
			Default Value: 1
	Method: TryCharacterCraftItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EEFB0
		Ram Offset 0x1848efbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: recipeId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: amount
			Type: System.Int32
			Default Value: 1
	Method: TryStopCraftItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F05F0
		Ram Offset 0x1848f11f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: recipeId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryInteractWithPrisoner:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF410
		Ram Offset 0x1848f0010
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
			Name: charm
			Type: ProjectM.EventHelper/PrisonInteraction
			Default Value: 
		Parameter 3:
			Name: prefabGUID_PrisonInteractBuff
			Type: System.Object
			Default Value: 
	Method: TryStopCharacterCraftItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F05A0
		Ram Offset 0x1848f11a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: recipeId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryToggleRefining:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0800
		Ram Offset 0x1848f1400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryInteractWithPrisoner:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF450
		Ram Offset 0x1848f0050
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
			Name: interaction
			Type: ProjectM.EventHelper/PrisonInteraction
			Default Value: 
		Parameter 3:
			Name: buff
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryToggleSalvage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0880
		Ram Offset 0x1848f1480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendOnMission:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFD80
		Ram Offset 0x1848f0980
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
			Name: servant1
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: servant2
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: servant3
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 6:
			Name: missionDataID
			Type: System.Int32
			Default Value: 
	Method: TryRestoreStation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF9A0
		Ram Offset 0x1848f05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryClaimAchievement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF000
		Ram Offset 0x1848efc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: achievement
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryClaimVBlood:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF050
		Ram Offset 0x1848efc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: source
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryEnterShapeshift:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EF2F0
		Ram Offset 0x1848efef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: shapeshift
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: exitOnSameForm
			Type: System.Boolean
			Default Value: 
	Method: TryUseDefaultAction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0A60
		Ram Offset 0x1848f1660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: action
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: exitOnSameForm
			Type: System.Boolean
			Default Value: 
	Method: TryUseEmote:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0AD0
		Ram Offset 0x1848f16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: action
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: exitOnSameForm
			Type: System.Boolean
			Default Value: 
	Method: TrySendInsertEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFCE0
		Ram Offset 0x1848f08e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendTerminateEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F00E0
		Ram Offset 0x1848f0ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendFinishConvertEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFC40
		Ram Offset 0x1848f0840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendReviveEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFFA0
		Ram Offset 0x1848f0ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendWakeUpEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0280
		Ram Offset 0x1848f0e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendSummonServantEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0040
		Ram Offset 0x1848f0c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendChangeServantNameEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFA20
		Ram Offset 0x1848f0620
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
			Name: name
			Type: System.String
			Default Value: 
	Method: TrySendUpgradeEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0180
		Ram Offset 0x1848f0d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendClaimEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFB40
		Ram Offset 0x1848f0740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySendDestroyPylonEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EFBC0
		Ram Offset 0x1848f07c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryActivateVBloodAbility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EEF40
		Ram Offset 0x1848efb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: ability
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: primary
			Type: System.Boolean
			Default Value: 
	Method: TrySendVivoxConnectEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0200
		Ram Offset 0x1848f0e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TrySendVivoxJoinChannelEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0240
		Ram Offset 0x1848f0e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TryUseItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048F0B40
		Ram Offset 0x1848f1740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: syncedEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: getItemDatasQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 5:
			Name: equippedItem
			Type: System.Nullable`1<ProjectM.EquipmentType>
			Default Value: 
		Parameter 6:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: TryUseServantItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048F0F40
		Ram Offset 0x1848f1b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: syncedEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: getItemDatasQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 5:
			Name: equippedItem
			Type: System.Nullable`1<ProjectM.EquipmentType>
			Default Value: 
		Parameter 6:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: TryTrackVBloodUnit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F0900
		Ram Offset 0x1848f1500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entryId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryStopTrackVBloodUnit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F06A0
		Ram Offset 0x1848f12a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 