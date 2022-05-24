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
		File Offset 0x023B4510
		Ram Offset 0x1823b5110
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B3A30
		Ram Offset 0x1823b4630
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A01080
		Ram Offset 0x181a01c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: AddChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x023B3580
		Ram Offset 0x1823b4180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B3B90
		Ram Offset 0x1823b4790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkNo
			Type: System.Int32
			Default Value: 
	Method: RemoveChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B3E40
		Ram Offset 0x1823b4a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: AddData:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x023B3840
		Ram Offset 0x1823b4440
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
		File Offset 0x023B3E80
		Ram Offset 0x1823b4a80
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
		File Offset 0x023B39C0
		Ram Offset 0x1823b45c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B3AE0
		Ram Offset 0x1823b46e0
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
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_ChunkCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B4620
		Ram Offset 0x1823b5220
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B4660
		Ram Offset 0x1823b5260
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x023B4810
		Ram Offset 0x1823b5410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023B3FF0
		Ram Offset 0x1823b4bf0
		Virtual Method Slot: 3
