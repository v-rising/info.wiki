Type: Epic.OnlineServices.Ecom.CopyOfferItemByIndexOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_OfferId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ItemIndex
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A22DD0
		Ram Offset 0x184a239d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_OfferId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A22E40
		Ram Offset 0x184a23a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ItemIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A22C60
		Ram Offset 0x184a23860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CopyOfferItemByIndexOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A22D40
		Ram Offset 0x184a23940
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A22BF0
		Ram Offset 0x184a237f0
		Virtual Method Slot: 5
