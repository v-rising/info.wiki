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
		File Offset 0x05E84960
		Ram Offset 0x185e85b60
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
		File Offset 0x05E84930
		Ram Offset 0x185e85b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
	Method: RemainingChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84950
		Ram Offset 0x185e85b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
	Method: ResetRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013339A0
		Ram Offset 0x181334ba0
		Virtual Method Slot: 65535
