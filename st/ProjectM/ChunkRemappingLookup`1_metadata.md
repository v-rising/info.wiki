Type: ProjectM.ChunkRemappingLookup`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _ReplaceMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<T>,T>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00520D60
		Ram Offset 0x180521960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replaceMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<T>, T>
			Default Value: 
	Method: TryFind:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BD180
		Ram Offset 0x1827bdd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: sourcePrefab
			Type: T
			Default Value: 
		Parameter 2:
			Name: replaceWith
			Type: T
			Default Value: 