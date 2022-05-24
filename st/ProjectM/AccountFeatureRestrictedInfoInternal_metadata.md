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
		File Offset 0x04948890
		Ram Offset 0x184949490
		Virtual Method Slot: 65535

	Method: set_VerificationURI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948900
		Ram Offset 0x184949500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948790
		Ram Offset 0x184949390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948800
		Ram Offset 0x184949400
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948730
		Ram Offset 0x184949330
		Virtual Method Slot: 5
