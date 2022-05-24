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
		File Offset 0x0296A7E0
		Ram Offset 0x18296b9e0
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0296A850
		Ram Offset 0x18296ba50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OwnershipStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.OwnershipStatus
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_OwnershipStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.OwnershipStatus
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0296A6B0
		Ram Offset 0x18296b8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.ItemOwnership
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0296A750
		Ram Offset 0x18296b950
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0296A650
		Ram Offset 0x18296b850
		Virtual Method Slot: 5
