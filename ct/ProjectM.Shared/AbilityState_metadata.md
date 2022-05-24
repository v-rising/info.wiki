Type: ProjectM.AbilityState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AbilityTypeFlag
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilityId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GroupEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CastStartTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False
