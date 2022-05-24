Type: Epic.OnlineServices.Platform.ClientCredentialsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ClientId
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientSecret
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023EEAA0
		Ram Offset 0x1823efca0
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EEB80
		Ram Offset 0x1823efd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientSecret:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023EEB10
		Ram Offset 0x1823efd10
		Virtual Method Slot: 65535

	Method: set_ClientSecret:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EEBF0
		Ram Offset 0x1823efdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EE940
		Ram Offset 0x1823efb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EEA10
		Ram Offset 0x1823efc10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EE8E0
		Ram Offset 0x1823efae0
		Virtual Method Slot: 5
