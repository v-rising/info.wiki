Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Port
		Type: System.UInt16
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_MaxAdditionalPortsToTry
		Type: System.UInt16
		Offset in Defining Type: 0x6
		Has Default: False

	Method: set_Port:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02130B00
		Ram Offset 0x182131d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: set_MaxAdditionalPortsToTry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02130AF0
		Ram Offset 0x182131cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02130A40
		Ram Offset 0x182131c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SetPortRangeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02130A60
		Ram Offset 0x182131c60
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
