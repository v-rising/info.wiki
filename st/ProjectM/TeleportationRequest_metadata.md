Type: ProjectM.TeleportationRequest:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PlayerEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TeleportationType
		Type: ProjectM.TeleportationType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FromTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ToTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CustomTravelBuffPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: EnableCheatChecks
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False
