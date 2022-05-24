Type: ProjectM.Terrain.ChunkSceneId:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.Terrain.ChunkSceneId>

	Field: Coordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SceneType
		Type: ProjectM.Terrain.ChunkSceneType
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D1D8A0
		Ram Offset 0x182d1eaa0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02D1D900
		Ram Offset 0x182d1eb00
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02593D10
		Ram Offset 0x182594f10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02593D10
		Ram Offset 0x182594f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02593DB0
		Ram Offset 0x182594fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSceneId
		File Offset 0x02D1D870
		Ram Offset 0x182d1ea70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: sceneType
			Type: ProjectM.Terrain.ChunkSceneType
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02D1D930
		Ram Offset 0x182d1eb30
		Virtual Method Slot: 3
