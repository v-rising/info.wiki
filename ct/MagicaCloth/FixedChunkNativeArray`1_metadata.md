Type: MagicaCloth.FixedChunkNativeArray`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: nativeArray0
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeArray1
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
		File Offset 0x0507F4C0
		Ram Offset 0x1850806c0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05076090
		Ram Offset 0x185077290
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA5BD0
		Ram Offset 0x180fa6dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: AddChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x05074B30
		Ram Offset 0x185075d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x041AEE90
		Ram Offset 0x1841b0090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: T
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05077DC0
		Ram Offset 0x185078fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkNo
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041B01D0
		Ram Offset 0x1841b13d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: Fill:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041AFEB0
		Ram Offset 0x1841b10b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
		Parameter 1:
			Name: data
			Type: T
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76AB0
		Ram Offset 0x180c77cb0
		Virtual Method Slot: 65535

	Method: get_ChunkCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05080260
		Ram Offset 0x185081460
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05081CB0
		Ram Offset 0x185082eb0
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x041B9990
		Ram Offset 0x1841bab90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041B9A40
		Ram Offset 0x1841bac40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x03E65160
		Ram Offset 0x183e66360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: SwapBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05079C70
		Ram Offset 0x18507ae70
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0507D000
		Ram Offset 0x18507e200
		Virtual Method Slot: 3
