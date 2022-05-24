Type: ProjectM.Equipment:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.Equipment/GearType

	Field: ArmorHeadgearSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ArmorHeadgearSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ArmorChestSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ArmorChestSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: WeaponSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: WeaponSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: GrimoireSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: GrimoireSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: ArmorFootgearSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ArmorFootgearSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ArmorLegsSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ArmorLegsSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ClothChestSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ClothChestSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: ClothLegsSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ClothLegsSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: CloakSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CloakSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: ArmorGlovesSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ArmorGlovesSlotId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: WeaponLevel
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ArmorLevel
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: SpellLevel
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LevelDamageSettings
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: EquippedItemDestroyedSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: UnarmedBuffPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: UnarmedBuffInstance
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: WeaponRunCycle
		Type: ProjectM.ModifiableInt
		Offset in Defining Type: 0xDC
		Has Default: False

	Method: IsEquipped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020074D0
		Ram Offset 0x1820080d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetEquipped:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02007B70
		Ram Offset 0x182008770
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
		File Offset 0x020074F0
		Ram Offset 0x1820080f0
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
		File Offset 0x02007330
		Ram Offset 0x182007f30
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
		File Offset 0x02007480
		Ram Offset 0x182008080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetEquipmentEntity:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x020070C0
		Ram Offset 0x182007cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: IsValidEquipmentType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020076C0
		Ram Offset 0x1820082c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetEquipmentItemId:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02007210
		Ram Offset 0x182007e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: GetAllEquipmentEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006C90
		Ram Offset 0x182007890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipment
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddEquipmentEntityIfNotNull:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02006C20
		Ram Offset 0x182007820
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
		File Offset 0x02007EC0
		Ram Offset 0x182008ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020076E0
		Ram Offset 0x1820082e0
		Virtual Method Slot: 65535

	Method: GetFullLevel:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02007290
		Ram Offset 0x182007e90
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
			Type: ProjectM.Equipment/GearType
			Default Value: 