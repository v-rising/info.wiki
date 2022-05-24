Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_AccountIdType
		Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Epic
		Type: System.IntPtr
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_External
		Type: System.IntPtr
		Offset in Defining Type: 0x4
		Has Default: False

	Method: get_Epic:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x01DDA3F0
		Ram Offset 0x181ddb5f0
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDA530
		Ram Offset 0x181ddb730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01DDA490
		Ram Offset 0x181ddb690
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDA600
		Ram Offset 0x181ddb800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDA2A0
		Ram Offset 0x181ddb4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDA210
		Ram Offset 0x181ddb410
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDA190
		Ram Offset 0x181ddb390
		Virtual Method Slot: 5
