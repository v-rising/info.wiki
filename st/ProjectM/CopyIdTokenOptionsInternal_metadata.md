Type: Epic.OnlineServices.Auth.CopyIdTokenOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A20AD0
		Ram Offset 0x184a216d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A208D0
		Ram Offset 0x184a214d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.CopyIdTokenOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A20940
		Ram Offset 0x184a21540
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A20810
		Ram Offset 0x184a21410
		Virtual Method Slot: 5
