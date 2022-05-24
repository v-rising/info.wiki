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
		File Offset 0x04F519A0
		Ram Offset 0x184f525a0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F4ABF0
		Ram Offset 0x184f4b7f0
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D530
		Ram Offset 0x18242e130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: AddChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x04F49A90
		Ram Offset 0x184f4a690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x02E3B330
		Ram Offset 0x182e3bf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: T
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F4C090
		Ram Offset 0x184f4cc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkNo
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E3CD00
		Ram Offset 0x182e3d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: Fill:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E3C6F0
		Ram Offset 0x182e3d2f0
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
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: get_ChunkCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F52570
		Ram Offset 0x184f53170
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F538C0
		Ram Offset 0x184f544c0
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x02E493D0
		Ram Offset 0x182e49fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E49450
		Ram Offset 0x182e4a050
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
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x023B6F70
		Ram Offset 0x1823b7b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: SwapBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F4D8C0
		Ram Offset 0x184f4e4c0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F4FD20
		Ram Offset 0x184f50920
		Virtual Method Slot: 3
