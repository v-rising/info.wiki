Type: ProjectM.Dead:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Static Field: HIDE_TIMEOUT
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Field: DestroyAfterDuration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ServerTimeOfDeath
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Killer
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: KillerSource
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DoNotDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False
