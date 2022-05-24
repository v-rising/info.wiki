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
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_UseManualAudioInput:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EEF570
		Ram Offset 0x182ef0770
		Virtual Method Slot: 65535

	Method: set_UseManualAudioInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEF6C0
		Ram Offset 0x182ef08c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_UseManualAudioOutput:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EEF5E0
		Ram Offset 0x182ef07e0
		Virtual Method Slot: 65535

	Method: set_UseManualAudioOutput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEF730
		Ram Offset 0x182ef0930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_LocalAudioDeviceInputStartsMuted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EEF500
		Ram Offset 0x182ef0700
		Virtual Method Slot: 65535

	Method: set_LocalAudioDeviceInputStartsMuted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEF650
		Ram Offset 0x182ef0850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEF3C0
		Ram Offset 0x182ef05c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LocalRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEF330
		Ram Offset 0x182ef0530
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
