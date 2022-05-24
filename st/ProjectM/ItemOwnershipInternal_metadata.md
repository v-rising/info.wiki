Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Id
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_OwnershipStatus
		Type: Epic.OnlineServices.Ecom.OwnershipStatus
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ADAFE0
		Ram Offset 0x184adbbe0
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADB050
		Ram Offset 0x184adbc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OwnershipStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.OwnershipStatus
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_OwnershipStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.OwnershipStatus
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADAEB0
		Ram Offset 0x184adbab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.ItemOwnership
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADAF50
		Ram Offset 0x184adbb50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADAE50
		Ram Offset 0x184adba50
		Virtual Method Slot: 5
