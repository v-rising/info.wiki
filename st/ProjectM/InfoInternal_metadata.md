Type: Epic.OnlineServices.Presence.InfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Status
		Type: Epic.OnlineServices.Presence.Status
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_UserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ProductId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ProductVersion
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Platform
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_RichText
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_RecordsCount
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_Records
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_ProductName
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.Status
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.Status
			Default Value: 
	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04AD00B0
		Ram Offset 0x184ad0cb0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD03F0
		Ram Offset 0x184ad0ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACFE60
		Ram Offset 0x184ad0a60
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD01A0
		Ram Offset 0x184ad0da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ProductVersion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACFF40
		Ram Offset 0x184ad0b40
		Virtual Method Slot: 65535

	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0280
		Ram Offset 0x184ad0e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACFDF0
		Ram Offset 0x184ad09f0
		Virtual Method Slot: 65535

	Method: set_Platform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0130
		Ram Offset 0x184ad0d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RichText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AD0040
		Ram Offset 0x184ad0c40
		Virtual Method Slot: 65535

	Method: set_RichText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0380
		Ram Offset 0x184ad0f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Records:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.DataRecord[]
		File Offset 0x04ACFFB0
		Ram Offset 0x184ad0bb0
		Virtual Method Slot: 65535

	Method: set_Records:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD02F0
		Ram Offset 0x184ad0ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: get_ProductName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACFED0
		Ram Offset 0x184ad0ad0
		Virtual Method Slot: 65535

	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0210
		Ram Offset 0x184ad0e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACFB30
		Ram Offset 0x184ad0730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.Info
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACFD60
		Ram Offset 0x184ad0960
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACFA90
		Ram Offset 0x184ad0690
		Virtual Method Slot: 5
