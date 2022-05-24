Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal:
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

	Field: m_StartTime
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_EndTime
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_StatNames
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_StatNamesCount
		Type: System.UInt32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F19D0
		Ram Offset 0x1828f2bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F1A40
		Ram Offset 0x1828f2c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F1950
		Ram Offset 0x1828f2b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_StatNames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F1AC0
		Ram Offset 0x1828f2cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F1B50
		Ram Offset 0x1828f2d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F16E0
		Ram Offset 0x1828f28e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.QueryStatsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F18C0
		Ram Offset 0x1828f2ac0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F1660
		Ram Offset 0x1828f2860
		Virtual Method Slot: 5
