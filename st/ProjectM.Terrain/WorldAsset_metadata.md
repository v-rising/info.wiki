Type: ProjectM.Terrain.WorldAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Terrain.WorldAsset/GlobalPatrol
		ProjectM.Terrain.WorldAsset/GlobalPatrolInstanceData
		ProjectM.Terrain.WorldAsset/GlobalPatrolNodeReference
		ProjectM.Terrain.WorldAsset/ChunkConfigData
		ProjectM.Terrain.WorldAsset/Chunk
		ProjectM.Terrain.WorldAsset/ChunkPortal
		ProjectM.Terrain.WorldAsset/ZoneDataOverride
		ProjectM.Terrain.WorldAsset/MapIconOverride

	Field: BlockSetReference
		Type: ProjectM.WeakAssetReference`1<ProjectM.Terrain.BlockSetData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SurfacePalette
		Type: SurfacePalette
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ChunkCount
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Chunks
		Type: ProjectM.Terrain.WorldAsset/Chunk[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: GlobalPatrols
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/GlobalPatrol>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: ResizeChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F0620
		Ram Offset 0x1811f1220
		Virtual Method Slot: 65535

	Method: TryGetChunkData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011F0750
		Ram Offset 0x1811f1350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Terrain.WorldAsset/Chunk
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
