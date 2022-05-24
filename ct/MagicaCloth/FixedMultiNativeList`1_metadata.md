Type: MagicaCloth.FixedMultiNativeList`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: nativeArray
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: emptyChunkList
		Type: System.Collections.Generic.List`1<MagicaCloth.ChunkData>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useChunkList
		Type: System.Collections.Generic.List`1<MagicaCloth.ChunkData>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: chunkSeed
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: initLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: emptyElement
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5F6C0
		Ram Offset 0x183e608c0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5EBE0
		Ram Offset 0x183e5fde0
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94930
		Ram Offset 0x180c95b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: AddChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03E5E730
		Ram Offset 0x183e5f930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5ED40
		Ram Offset 0x183e5ff40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkNo
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5EFF0
		Ram Offset 0x183e601f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: AddData:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03E5E9F0
		Ram Offset 0x183e5fbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
		Parameter 1:
			Name: data
			Type: T
			Default Value: 
	Method: RemoveData:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03E5F030
		Ram Offset 0x183e60230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
		Parameter 1:
			Name: data
			Type: T
			Default Value: 
	Method: ClearData:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03E5EB70
		Ram Offset 0x183e5fd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5EC90
		Ram Offset 0x183e5fe90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
		Parameter 1:
			Name: act
			Type: System.Action`1<T>
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_ChunkCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E5F7D0
		Ram Offset 0x183e609d0
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E5F810
		Ram Offset 0x183e60a10
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x03E5F9C0
		Ram Offset 0x183e60bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03E5F1A0
		Ram Offset 0x183e603a0
		Virtual Method Slot: 3
