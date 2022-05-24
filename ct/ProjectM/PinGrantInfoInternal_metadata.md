Type: Epic.OnlineServices.Auth.PinGrantInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UserCode
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VerificationURI
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ExpiresIn
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_VerificationURIComplete
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_UserCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025A1F10
		Ram Offset 0x1825a3110
		Virtual Method Slot: 65535

	Method: set_UserCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A2060
		Ram Offset 0x1825a3260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_VerificationURI:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025A1FF0
		Ram Offset 0x1825a31f0
		Virtual Method Slot: 65535

	Method: set_VerificationURI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A2140
		Ram Offset 0x1825a3340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_VerificationURIComplete:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025A1F80
		Ram Offset 0x1825a3180
		Virtual Method Slot: 65535

	Method: set_VerificationURIComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A20D0
		Ram Offset 0x1825a32d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A1D50
		Ram Offset 0x1825a2f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.PinGrantInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A1E80
		Ram Offset 0x1825a3080
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A1CD0
		Ram Offset 0x1825a2ed0
		Virtual Method Slot: 5
