Type: ProjectM.ChunkRangeNoWrap:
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
		Return Type: System.Boolean
		File Offset 0x0455F510
		Ram Offset 0x184560110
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
		Parameter 3:
			Name: resetRange
			Type: System.Boolean
			Default Value: 
	Method: ExecuteChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455F4E0
		Ram Offset 0x1845600e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
	Method: RemainingChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455F500
		Ram Offset 0x184560100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
	Method: ResetRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0060DEF0
		Ram Offset 0x18060eaf0
		Virtual Method Slot: 65535
