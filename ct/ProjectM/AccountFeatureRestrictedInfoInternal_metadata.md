Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_VerificationURI
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_VerificationURI:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022E37C0
		Ram Offset 0x1822e49c0
		Virtual Method Slot: 65535

	Method: set_VerificationURI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E3830
		Ram Offset 0x1822e4a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E36C0
		Ram Offset 0x1822e48c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E3730
		Ram Offset 0x1822e4930
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E3660
		Ram Offset 0x1822e4860
		Virtual Method Slot: 5
