Type: Epic.OnlineServices.PageResultInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_StartIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Count
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_TotalCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_StartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: set_StartIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0077ED40
		Ram Offset 0x18077f940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_Count:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_TotalCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBAF20
		Ram Offset 0x180dbbb20
		Virtual Method Slot: 65535

	Method: set_TotalCount:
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
		File Offset 0x04A8F3E0
		Ram Offset 0x184a8ffe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PageResult
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B62450
		Ram Offset 0x184b63050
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
