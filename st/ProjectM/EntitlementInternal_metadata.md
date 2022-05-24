Type: Epic.OnlineServices.Ecom.EntitlementInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_EntitlementName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_EntitlementId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CatalogItemId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ServerIndex
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Redeemed
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_EndTimestamp
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_EntitlementName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A35FB0
		Ram Offset 0x184a36bb0
		Virtual Method Slot: 65535

	Method: set_EntitlementName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A36170
		Ram Offset 0x184a36d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_EntitlementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A35F40
		Ram Offset 0x184a36b40
		Virtual Method Slot: 65535

	Method: set_EntitlementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A36100
		Ram Offset 0x184a36d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CatalogItemId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A35ED0
		Ram Offset 0x184a36ad0
		Virtual Method Slot: 65535

	Method: set_CatalogItemId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A36090
		Ram Offset 0x184a36c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ServerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_ServerIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Redeemed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A36020
		Ram Offset 0x184a36c20
		Virtual Method Slot: 65535

	Method: set_Redeemed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A361E0
		Ram Offset 0x184a36de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_EndTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_EndTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BBB0
		Ram Offset 0x18479c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A35CB0
		Ram Offset 0x184a368b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.Entitlement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A35E40
		Ram Offset 0x184a36a40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A35C30
		Ram Offset 0x184a36830
		Virtual Method Slot: 5
