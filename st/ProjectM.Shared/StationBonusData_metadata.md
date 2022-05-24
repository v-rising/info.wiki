Type: ProjectM.StationBonusData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Guid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BonusType
		Type: ProjectM.StationBonusType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Requirement
		Type: ProjectM.StationBonusRequirement
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ModificationValue
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False
