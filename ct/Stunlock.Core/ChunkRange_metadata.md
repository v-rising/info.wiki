Type: ProjectM.ChunkRange:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _StartIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Count
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _TotalChunkCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: UpdateChunkRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E84B30
		Ram Offset 0x185e85d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkCountInQuery
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: frameRate
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: updateFrequency
			Type: System.Single
			Default Value: 
	Method: UpdateChunkRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E84AB0
		Ram Offset 0x185e85cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkCountInQuery
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxChunksPerFrame
			Type: System.Int32
			Default Value: 
	Method: ExecuteChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84A70
		Ram Offset 0x185e85c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 