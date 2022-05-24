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
		File Offset 0x024FCE10
		Ram Offset 0x1824fe010
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FCF50
		Ram Offset 0x1824fe150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024FCEB0
		Ram Offset 0x1824fe0b0
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FD020
		Ram Offset 0x1824fe220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FCC30
		Ram Offset 0x1824fde30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FCD80
		Ram Offset 0x1824fdf80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FCBB0
		Ram Offset 0x1824fddb0
		Virtual Method Slot: 5
