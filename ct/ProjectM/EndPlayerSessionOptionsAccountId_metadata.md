Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: m_AccountIdType
		Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Epic
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_External
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_AccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_AccountIdType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
			Default Value: 
	Method: get_Epic:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x024FD4B0
		Ram Offset 0x1824fe6b0
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FD6D0
		Ram Offset 0x1824fe8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024FD550
		Ram Offset 0x1824fe750
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FD770
		Ram Offset 0x1824fe970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
		File Offset 0x024FD660
		Ram Offset 0x1824fe860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
		File Offset 0x024FD5F0
		Ram Offset 0x1824fe7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x024FD310
		Ram Offset 0x1824fe510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountIdInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FD0F0
		Ram Offset 0x1824fe2f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
