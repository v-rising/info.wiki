Type: ProjectM.EventHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.EventHelper/PrisonInteraction

	Method: TryMoveToInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022588A0
		Ram Offset 0x182259aa0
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
		File Offset 0x022586E0
		Ram Offset 0x1822598e0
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
		File Offset 0x02258390
		Ram Offset 0x182259590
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
		File Offset 0x022582E0
		Ram Offset 0x1822594e0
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
		File Offset 0x022597F0
		Ram Offset 0x18225a9f0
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
		File Offset 0x02257FD0
		Ram Offset 0x1822591d0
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
		File Offset 0x02258610
		Ram Offset 0x182259810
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
		File Offset 0x02259530
		Ram Offset 0x18225a730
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
		File Offset 0x02259600
		Ram Offset 0x18225a800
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
		File Offset 0x022589C0
		Ram Offset 0x182259bc0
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
		File Offset 0x02258970
		Ram Offset 0x182259b70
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
		File Offset 0x02258260
		Ram Offset 0x182259460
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
		File Offset 0x02259AC0
		Ram Offset 0x18225acc0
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
		File Offset 0x02259430
		Ram Offset 0x18225a630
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
		File Offset 0x022594B0
		Ram Offset 0x18225a6b0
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
		File Offset 0x02258470
		Ram Offset 0x182259670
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
		File Offset 0x022581B0
		Ram Offset 0x1822593b0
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
		File Offset 0x022580C0
		Ram Offset 0x1822592c0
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
		File Offset 0x02259700
		Ram Offset 0x18225a900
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
		File Offset 0x02258520
		Ram Offset 0x182259720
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
		File Offset 0x022596B0
		Ram Offset 0x18225a8b0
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
		File Offset 0x02259910
		Ram Offset 0x18225ab10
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
		File Offset 0x02258560
		Ram Offset 0x182259760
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
		File Offset 0x02259990
		Ram Offset 0x18225ab90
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
		File Offset 0x02258E90
		Ram Offset 0x18225a090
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
		File Offset 0x02258AB0
		Ram Offset 0x182259cb0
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
		File Offset 0x02258110
		Ram Offset 0x182259310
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
		File Offset 0x02258160
		Ram Offset 0x182259360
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
		File Offset 0x02258400
		Ram Offset 0x182259600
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
		File Offset 0x02259B70
		Ram Offset 0x18225ad70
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
		File Offset 0x02259BE0
		Ram Offset 0x18225ade0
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
		File Offset 0x02258DF0
		Ram Offset 0x182259ff0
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
		File Offset 0x022591F0
		Ram Offset 0x18225a3f0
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
		File Offset 0x02258D50
		Ram Offset 0x182259f50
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
		File Offset 0x022590B0
		Ram Offset 0x18225a2b0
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
		File Offset 0x02259390
		Ram Offset 0x18225a590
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
		File Offset 0x02259150
		Ram Offset 0x18225a350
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
		File Offset 0x02258B30
		Ram Offset 0x182259d30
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
		File Offset 0x02259290
		Ram Offset 0x18225a490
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
		File Offset 0x02258C50
		Ram Offset 0x182259e50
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
		File Offset 0x02258CD0
		Ram Offset 0x182259ed0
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
		File Offset 0x02258050
		Ram Offset 0x182259250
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
		File Offset 0x02259310
		Ram Offset 0x18225a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TrySendVivoxJoinChannelEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02259350
		Ram Offset 0x18225a550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TryUseItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02259C50
		Ram Offset 0x18225ae50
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
		File Offset 0x0225A050
		Ram Offset 0x18225b250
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
		File Offset 0x02259A10
		Ram Offset 0x18225ac10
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
		File Offset 0x022597B0
		Ram Offset 0x18225a9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 