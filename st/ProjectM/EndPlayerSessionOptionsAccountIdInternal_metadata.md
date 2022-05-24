Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountIdInternal:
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
		File Offset 0x04A348C0
		Ram Offset 0x184a354c0
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A34A00
		Ram Offset 0x184a35600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A34960
		Ram Offset 0x184a35560
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A34AD0
		Ram Offset 0x184a356d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A346E0
		Ram Offset 0x184a352e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A34830
		Ram Offset 0x184a35430
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A34660
		Ram Offset 0x184a35260
		Virtual Method Slot: 5
