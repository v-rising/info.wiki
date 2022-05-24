Type: Epic.OnlineServices.Presence.DataRecordInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Key
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Value
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AE4D90
		Ram Offset 0x182ae5f90
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4E70
		Ram Offset 0x182ae6070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AE4E00
		Ram Offset 0x182ae6000
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4EE0
		Ram Offset 0x182ae60e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4C20
		Ram Offset 0x182ae5e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.DataRecord
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4D00
		Ram Offset 0x182ae5f00
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4BB0
		Ram Offset 0x182ae5db0
		Virtual Method Slot: 5
