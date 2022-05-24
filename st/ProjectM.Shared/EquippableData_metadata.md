Type: ProjectM.EquippableData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: BuffGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: WeaponType
		Type: ProjectM.WeaponType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: EquipmentSet
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SCTBrokenText
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DurabilitySettings
		Type: ProjectM.Item_DurabilitySettings
		Offset in Defining Type: 0x20
		Has Default: False
