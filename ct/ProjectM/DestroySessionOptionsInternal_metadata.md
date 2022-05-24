Type: Epic.OnlineServices.Sessions.DestroySessionOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02429EE0
		Ram Offset 0x18242b0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02429E70
		Ram Offset 0x18242b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.DestroySessionOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02429DE0
		Ram Offset 0x18242afe0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02429D80
		Ram Offset 0x18242af80
		Virtual Method Slot: 5
