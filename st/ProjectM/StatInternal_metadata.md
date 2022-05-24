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
		File Offset 0x04B9AF80
		Ram Offset 0x184b9bb80
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B100
		Ram Offset 0x184b9bd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_StartTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x04B9AFF0
		Ram Offset 0x184b9bbf0
		Virtual Method Slot: 65535

	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B170
		Ram Offset 0x184b9bd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_EndTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x04B9AEF0
		Ram Offset 0x184b9baf0
		Virtual Method Slot: 65535

	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B080
		Ram Offset 0x184b9bc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9ACE0
		Ram Offset 0x184b9b8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.Stat
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9AE60
		Ram Offset 0x184b9ba60
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9AC80
		Ram Offset 0x184b9b880
		Virtual Method Slot: 5
