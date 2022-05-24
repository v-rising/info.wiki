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
		File Offset 0x0479DCB0
		Ram Offset 0x18479e8b0
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479DDF0
		Ram Offset 0x18479e9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0479DD50
		Ram Offset 0x18479e950
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479DEC0
		Ram Offset 0x18479eac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479DB60
		Ram Offset 0x18479e760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479DAD0
		Ram Offset 0x18479e6d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479DA50
		Ram Offset 0x18479e650
		Virtual Method Slot: 5
