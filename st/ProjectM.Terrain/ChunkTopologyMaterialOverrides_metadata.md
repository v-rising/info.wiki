Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride

	Field: MaterialOverrides
		Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride[]
		Offset in Defining Type: 0x18
		Has Default: False

	Method: CreateChunkMaterialRemappingLookup:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<UnityEngine.Material, UnityEngine.Material>
		File Offset 0x01809750
		Ram Offset 0x18180a350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
	Method: RemapChunkOverrideMaterials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018099A0
		Ram Offset 0x18180a5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: materialRemappings
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Material, UnityEngine.Material>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
