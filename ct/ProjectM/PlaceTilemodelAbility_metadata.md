Type: ProjectM.PlaceTilemodelAbility:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnTranslation
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnTileRotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TransformedTileModel
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x14
		Has Default: False
