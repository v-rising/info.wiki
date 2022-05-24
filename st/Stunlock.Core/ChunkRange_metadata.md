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
		File Offset 0x0455F6E0
		Ram Offset 0x1845602e0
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
		File Offset 0x0455F660
		Ram Offset 0x184560260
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
		File Offset 0x0455F620
		Ram Offset 0x184560220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 