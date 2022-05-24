Type: Epic.OnlineServices.RTC.ParticipantMetadataInternal:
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
		File Offset 0x02AC2110
		Ram Offset 0x182ac3310
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC21F0
		Ram Offset 0x182ac33f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AC2180
		Ram Offset 0x182ac3380
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC2260
		Ram Offset 0x182ac3460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC2030
		Ram Offset 0x182ac3230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.ParticipantMetadata
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1FA0
		Ram Offset 0x182ac31a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1F30
		Ram Offset 0x182ac3130
		Virtual Method Slot: 5
