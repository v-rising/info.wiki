Type: ProjectM.InventoryUtilities_Events:
	Base Class: 
		System.Object

	Interfaces:

	Method: SendTryUseItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8B60
		Ram Offset 0x184ad9760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: targetItem
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SendTryEquipItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8670
		Ram Offset 0x184ad9270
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
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: isInventoryEquipped
			Type: System.Boolean
			Default Value: 
	Method: SendTryEquipServantItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8770
		Ram Offset 0x184ad9370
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
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: isInventoryEquipped
			Type: System.Boolean
			Default Value: 
	Method: SendTryTransferEquipment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8820
		Ram Offset 0x184ad9420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
		Parameter 3:
			Name: fromServant
			Type: System.Boolean
			Default Value: 
	Method: SendTryEquipItemFromInventory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8600
		Ram Offset 0x184ad9200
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
			Name: fromInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: isInventoryEquipped
			Type: System.Boolean
			Default Value: 
	Method: SendTryEquipServantItemFromInventory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD86C0
		Ram Offset 0x184ad92c0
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
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: fromInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 4:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: isInventoryEquipped
			Type: System.Boolean
			Default Value: 
	Method: SendTryUnequipItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD88E0
		Ram Offset 0x184ad94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: SendTryUnequipItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8950
		Ram Offset 0x184ad9550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
		Parameter 2:
			Name: toSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: SendTryUnequipServantItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD89D0
		Ram Offset 0x184ad95d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
		Parameter 2:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SendTryUnequipServantItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8A90
		Ram Offset 0x184ad9690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
		Parameter 2:
			Name: toSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 4:
			Name: fromEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SendTryDropItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD85B0
		Ram Offset 0x184ad91b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: SendTryDropEquippedItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD8560
		Ram Offset 0x184ad9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 