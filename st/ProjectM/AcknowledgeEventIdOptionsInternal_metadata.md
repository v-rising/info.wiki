Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UiEventId
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Result
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_UiEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: set_Result:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A970
		Ram Offset 0x18494b570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A990
		Ram Offset 0x18494b590
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
