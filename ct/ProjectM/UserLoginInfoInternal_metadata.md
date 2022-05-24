Type: Epic.OnlineServices.Connect.UserLoginInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026DA130
		Ram Offset 0x1826db330
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA1A0
		Ram Offset 0x1826db3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA030
		Ram Offset 0x1826db230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.UserLoginInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA0A0
		Ram Offset 0x1826db2a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D9FD0
		Ram Offset 0x1826db1d0
		Virtual Method Slot: 5
