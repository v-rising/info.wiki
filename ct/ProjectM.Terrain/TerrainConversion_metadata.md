Type: ProjectM.Terrain.TerrainConversion:
	Base Class: 
		System.Object

	Interfaces:

	Method: AttachEssentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2B780
		Ram Offset 0x182a2c980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authoringObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: chunkId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 3:
			Name: conversionRotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 4:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 5:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 6:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 7:
			Name: editorAuthoring
			Type: System.Boolean
			Default Value: 
	Method: AuthorPaintedTilesBuffer:
		Accessibility: Private
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.PaintedTilesForBaking>
		File Offset 0x02A2B920
		Ram Offset 0x182a2cb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authoringObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 4:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 5:
			Name: editorAuthoring
			Type: System.Boolean
			Default Value: 
	Method: FillReplaceDropTableBufferDeterministicOrder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A2B970
		Ram Offset 0x182a2cb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: replaceDropTableBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceDropTableElement>
			Default Value: 
	Method: FillReplaceRandomizedSpawnChainBufferDeterministicOrder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A2BD10
		Ram Offset 0x182a2cf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: replaceSpawnChainBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceRandomizedSpawnChainElement>
			Default Value: 
	Method: AuthorControllableAreas:
		Accessibility: Private
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ControllableAreaIdBuffer>
		File Offset 0x02A2B7D0
		Ram Offset 0x182a2c9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 3:
			Name: editorAuthoring
			Type: System.Boolean
			Default Value: 
	Method: AddTileSizedBuffer:
		Accessibility: Private
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: chunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetLargestSurfaceBounds:
		Accessibility: Private
		Return Type: ProjectM.Terrain.LargestFluffBounds
		File Offset 0x02A2C0C0
		Ram Offset 0x182a2d2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 