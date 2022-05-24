Type: ProjectM.RespawnCharacter:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TimeOfReady
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TimeOfDeath
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MinTimeToRespawn
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SpawnPointIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TimeToSpawn
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FadeEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: SpawnLocationIcon
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IsReadyToRespawn
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ChoiceHasBeenMade
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Field: IsRespawning
		Type: System.Boolean
		Offset in Defining Type: 0x2E
		Has Default: False
