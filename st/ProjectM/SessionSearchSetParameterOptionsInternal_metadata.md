Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Parameter
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ComparisonOp
		Type: Epic.OnlineServices.ComparisonOp
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Parameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D03B0
		Ram Offset 0x1848d0fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.AttributeData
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
		File Offset 0x048D0370
		Ram Offset 0x1848d0f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D02D0
		Ram Offset 0x1848d0ed0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D0270
		Ram Offset 0x1848d0e70
		Virtual Method Slot: 5
