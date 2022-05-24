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
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: set_Result:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E58A0
		Ram Offset 0x1822e6aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E58C0
		Ram Offset 0x1822e6ac0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
