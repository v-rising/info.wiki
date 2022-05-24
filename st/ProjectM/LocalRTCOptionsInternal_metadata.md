Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Flags
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_UseManualAudioInput
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UseManualAudioOutput
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: m_LocalAudioDeviceInputStartsMuted
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Flags:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_UseManualAudioInput:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04C1A930
		Ram Offset 0x184c1b530
		Virtual Method Slot: 65535

	Method: set_UseManualAudioInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1AA80
		Ram Offset 0x184c1b680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_UseManualAudioOutput:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04C1A9A0
		Ram Offset 0x184c1b5a0
		Virtual Method Slot: 65535

	Method: set_UseManualAudioOutput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1AAF0
		Ram Offset 0x184c1b6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_LocalAudioDeviceInputStartsMuted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04C1A8C0
		Ram Offset 0x184c1b4c0
		Virtual Method Slot: 65535

	Method: set_LocalAudioDeviceInputStartsMuted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1AA10
		Ram Offset 0x184c1b610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1A780
		Ram Offset 0x184c1b380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LocalRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1A6F0
		Ram Offset 0x184c1b2f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
