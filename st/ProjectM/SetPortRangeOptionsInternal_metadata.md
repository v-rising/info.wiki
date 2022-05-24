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
		File Offset 0x048D76D0
		Ram Offset 0x1848d82d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: set_MaxAdditionalPortsToTry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D76C0
		Ram Offset 0x1848d82c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7610
		Ram Offset 0x1848d8210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SetPortRangeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7630
		Ram Offset 0x1848d8230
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
