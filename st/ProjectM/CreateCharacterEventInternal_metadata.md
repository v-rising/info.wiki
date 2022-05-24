Type: ProjectM.CreateCharacterEventInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FromCharacter
		Type: ProjectM.Network.FromCharacter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Customization
		Type: ProjectM.CustomizationFeatures
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FadeOutEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Done
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnLocationIcon
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x2C
		Has Default: False
