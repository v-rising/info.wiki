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
		File Offset 0x04B628D0
		Ram Offset 0x184b634d0
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B629B0
		Ram Offset 0x184b635b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B62940
		Ram Offset 0x184b63540
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B62A20
		Ram Offset 0x184b63620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B627F0
		Ram Offset 0x184b633f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.ParticipantMetadata
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B62760
		Ram Offset 0x184b63360
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B626F0
		Ram Offset 0x184b632f0
		Virtual Method Slot: 5
