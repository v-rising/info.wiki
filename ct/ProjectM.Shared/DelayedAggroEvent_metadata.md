Type: ProjectM.DelayedAggroEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Source
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Reason
		Type: ProjectM.AggroReason
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RealizationTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False
