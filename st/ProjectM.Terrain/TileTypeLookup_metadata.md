Type: ProjectM.Terrain.TileTypeLookup:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: PersistentTileTypeByIndex
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockCornerConfiguration>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TypeToIndex
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_IdCount:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00DBE8C0
		Ram Offset 0x180dbf4c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111C8E0
		Ram Offset 0x18111d4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: persistentTileTypeByIndex
			Type: System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType>
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111C880
		Ram Offset 0x18111d480
		Virtual Method Slot: 4
