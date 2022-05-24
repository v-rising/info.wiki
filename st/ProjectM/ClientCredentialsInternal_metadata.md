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
		File Offset 0x049BE410
		Ram Offset 0x1849bf010
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BE4F0
		Ram Offset 0x1849bf0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientSecret:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049BE480
		Ram Offset 0x1849bf080
		Virtual Method Slot: 65535

	Method: set_ClientSecret:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BE560
		Ram Offset 0x1849bf160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BE2B0
		Ram Offset 0x1849beeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BE380
		Ram Offset 0x1849bef80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BE250
		Ram Offset 0x1849bee50
		Virtual Method Slot: 5
