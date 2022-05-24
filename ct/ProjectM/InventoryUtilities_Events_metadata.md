Type: ProjectM.InventoryUtilities_Events:
	Base Class: 
		System.Object

	Interfaces:

	Method: SendTryUseItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02968360
		Ram Offset 0x182969560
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
		File Offset 0x02967E70
		Ram Offset 0x182969070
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
		File Offset 0x02967F70
		Ram Offset 0x182969170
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
		File Offset 0x02968020
		Ram Offset 0x182969220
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
		File Offset 0x02967E00
		Ram Offset 0x182969000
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
		File Offset 0x02967EC0
		Ram Offset 0x1829690c0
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
		File Offset 0x029680E0
		Ram Offset 0x1829692e0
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
		File Offset 0x02968150
		Ram Offset 0x182969350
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
		File Offset 0x029681D0
		Ram Offset 0x1829693d0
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
		File Offset 0x02968290
		Ram Offset 0x182969490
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
		File Offset 0x02967DB0
		Ram Offset 0x182968fb0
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
		File Offset 0x02967D60
		Ram Offset 0x182968f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 