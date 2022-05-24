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
		File Offset 0x04A49330
		Ram Offset 0x184a49f30
		Virtual Method Slot: 65535

	Method: set_UserCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A49480
		Ram Offset 0x184a4a080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_VerificationURI:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A49410
		Ram Offset 0x184a4a010
		Virtual Method Slot: 65535

	Method: set_VerificationURI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A49560
		Ram Offset 0x184a4a160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_VerificationURIComplete:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A493A0
		Ram Offset 0x184a49fa0
		Virtual Method Slot: 65535

	Method: set_VerificationURIComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A494F0
		Ram Offset 0x184a4a0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A49170
		Ram Offset 0x184a49d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.PinGrantInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A492A0
		Ram Offset 0x184a49ea0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A490F0
		Ram Offset 0x184a49cf0
		Virtual Method Slot: 5
