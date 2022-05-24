Type: Epic.OnlineServices.KWS.UpdateParentEmailOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ParentEmail
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD02B0
		Ram Offset 0x181dd14b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_ParentEmail:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD0320
		Ram Offset 0x181dd1520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD0140
		Ram Offset 0x181dd1340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.KWS.UpdateParentEmailOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD0220
		Ram Offset 0x181dd1420
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD00D0
		Ram Offset 0x181dd12d0
		Virtual Method Slot: 5
