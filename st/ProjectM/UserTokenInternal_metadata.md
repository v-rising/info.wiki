Type: Epic.OnlineServices.RTCAdmin.UserTokenInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ProductUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Token
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_ProductUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04A89CC0
		Ram Offset 0x184a8a8c0
		Virtual Method Slot: 65535

	Method: set_ProductUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89DB0
		Ram Offset 0x184a8a9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A89D40
		Ram Offset 0x184a8a940
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89E20
		Ram Offset 0x184a8aa20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89B50
		Ram Offset 0x184a8a750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAdmin.UserToken
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89C30
		Ram Offset 0x184a8a830
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89AE0
		Ram Offset 0x184a8a6e0
		Virtual Method Slot: 5
