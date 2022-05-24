Type: Epic.OnlineServices.PageQueryInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_StartIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_MaxCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_StartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_StartIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_MaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBAF20
		Ram Offset 0x180dbbb20
		Virtual Method Slot: 65535

	Method: set_MaxCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0236B8A0
		Ram Offset 0x18236c4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B62270
		Ram Offset 0x184b62e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PageQuery
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B621E0
		Ram Offset 0x184b62de0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
