Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SnapshotId
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_Key
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Value
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_SnapshotId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049519C0
		Ram Offset 0x1849525c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951A30
		Ram Offset 0x184952630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951850
		Ram Offset 0x184952450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951930
		Ram Offset 0x184952530
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049517E0
		Ram Offset 0x1849523e0
		Virtual Method Slot: 5
