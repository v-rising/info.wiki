Type: ProjectM.BloodQualityChange:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Quality
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BloodType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BloodSource
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ForceReapplyBuff
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False
