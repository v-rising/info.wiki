Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Key
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ComparisonOp
		Type: Epic.OnlineServices.ComparisonOp
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D0170
		Ram Offset 0x1848d0d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ComparisonOp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ComparisonOp
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D0040
		Ram Offset 0x1848d0c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D00E0
		Ram Offset 0x1848d0ce0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CFFE0
		Ram Offset 0x1848d0be0
		Virtual Method Slot: 5
