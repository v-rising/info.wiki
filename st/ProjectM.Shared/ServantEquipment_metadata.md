Type: ProjectM.ServantEquipment:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.ServantEquipment/GearType

	Field: ArmorChestSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ArmorChestSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: WeaponSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: WeaponSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GrimoireSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GrimoireSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ArmorFootgearSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ArmorFootgearSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: ArmorLegsSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ArmorLegsSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ArmorGlovesSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ArmorGlovesSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x5C
		Has Default: False

	Method: CanEquip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01537C90
		Ram Offset 0x181538890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: IsEquipped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01538150
		Ram Offset 0x181538d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetEquipped:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01538660
		Ram Offset 0x181539260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
		Parameter 1:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsEquipped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01538170
		Ram Offset 0x181538d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: IsEquipped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015382B0
		Ram Offset 0x181538eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: IsEquipped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01538100
		Ram Offset 0x181538d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetEquipmentEntity:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01537F80
		Ram Offset 0x181538b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetEquipmentItemId:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x01538090
		Ram Offset 0x181538c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetAllEquipmentEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01537CE0
		Ram Offset 0x1815388e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipment
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddEquipmentEntityIfNotNull:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01537C20
		Ram Offset 0x181538820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: equipment
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: UnequipItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01538890
		Ram Offset 0x181539490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015383A0
		Ram Offset 0x181538fa0
		Virtual Method Slot: 65535

	Method: ConvertEquipmentLevel:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01537CB0
		Ram Offset 0x1815388b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipment
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: gearType
			Type: ProjectM.ServantEquipment/GearType
			Default Value: 