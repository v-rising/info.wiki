Type: ProjectM.Terrain.BlockPrefabEntity:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: BlockTypeId
		Type: ProjectM.Terrain.BlockTypeId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PrefabEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RotationOffset
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TranslationOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnRateFactor
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: get_Invalid:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockPrefabEntity
		File Offset 0x00E9E380
		Ram Offset 0x180e9ef80
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockPrefabEntity
		File Offset 0x018035D0
		Ram Offset 0x1818041d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseVariant
			Type: ProjectM.Terrain.BaseBlockVariantBuffer
			Default Value: 
		Parameter 1:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 2:
			Name: baseTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 3:
			Name: levelDiff
			Type: System.Int32
			Default Value: 