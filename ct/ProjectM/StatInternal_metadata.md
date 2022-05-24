Type: Epic.OnlineServices.Stats.StatInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Name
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

	Field: m_Value
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C07E60
		Ram Offset 0x182c09060
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C07FE0
		Ram Offset 0x182c091e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_StartTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x02C07ED0
		Ram Offset 0x182c090d0
		Virtual Method Slot: 65535

	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C08050
		Ram Offset 0x182c09250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_EndTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x02C07DD0
		Ram Offset 0x182c08fd0
		Virtual Method Slot: 65535

	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C07F60
		Ram Offset 0x182c09160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C07BC0
		Ram Offset 0x182c08dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.Stat
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C07D40
		Ram Offset 0x182c08f40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C07B60
		Ram Offset 0x182c08d60
		Virtual Method Slot: 5
