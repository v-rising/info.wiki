Type: ProjectM.EntityRange:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _GlobalStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TotalCountToIterate
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _WrappedCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _TotalEntityCount
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _WrapThisFrame
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_GlobalEnd:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0455F9C0
		Ram Offset 0x1845605c0
		Virtual Method Slot: 65535

	Method: UpdateEntityRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455F970
		Ram Offset 0x184560570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: totalEntityCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entitiesToProcessEachFrame
			Type: System.Int32
			Default Value: 
	Method: ExecuteChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455F7C0
		Ram Offset 0x1845603c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: firstEntityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entitiesInChunk
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: chunkStartIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: chunkCount
			Type: System.Int32
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0455F840
		Ram Offset 0x184560440
		Virtual Method Slot: 3
