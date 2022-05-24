Type: VivoxUnity.Private.ChannelParticipant:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IParticipant
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<System.String>
		System.ComponentModel.INotifyPropertyChanged
		VivoxUnity.IParticipantProperties

	Nested Types:
		VivoxUnity.Private.ChannelParticipant/<>c__DisplayClass43_0

	Field: _parent
		Type: VivoxUnity.Private.ChannelSession
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _speechDetected
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _textActive
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: _audioActive
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: _audioEnergy
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _isMutedForEveryone
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _unavailableCaptureDevice
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: _unavailableRenderDevice
		Type: System.Boolean
		Offset in Defining Type: 0x2A
		Has Default: False

	Field: _localMute
		Type: System.Boolean
		Offset in Defining Type: 0x2B
		Has Default: False

	Field: _localVolumeAdjustment
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <IsSelf>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Account>k__BackingField
		Type: VivoxUnity.AccountId
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <Key>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get__internalMute:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x034877A0
		Ram Offset 0x1834889a0
		Virtual Method Slot: 65535

	Method: set__internalMute:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03487E00
		Ram Offset 0x183489000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set__internalVolumeAdjustment:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03487E90
		Ram Offset 0x183489090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487610
		Ram Offset 0x183488810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: VivoxUnity.Private.ChannelSession
			Default Value: 
		Parameter 1:
			Name: theEvent
			Type: vx_evt_participant_added_t
			Default Value: 
	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487700
		Ram Offset 0x183488900
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034877B0
		Ram Offset 0x1834889b0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_IsSelf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 8

	Method: get_Account:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 4

	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 5

	Method: get_SpeechDetected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3B4D0
		Ram Offset 0x180d3c6d0
		Virtual Method Slot: 9

	Method: set_SpeechDetected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487C50
		Ram Offset 0x183488e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_IsMutedForAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487A20
		Ram Offset 0x183488c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_LocalMute:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034877A0
		Ram Offset 0x1834889a0
		Virtual Method Slot: 10

	Method: set_LocalMute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487AB0
		Ram Offset 0x183488cb0
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_InText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487990
		Ram Offset 0x183488b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_InAudio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487900
		Ram Offset 0x183488b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_UnavailableCaptureDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487CE0
		Ram Offset 0x183488ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_UnavailableRenderDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487D70
		Ram Offset 0x183488f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_AudioEnergy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03487850
		Ram Offset 0x183488a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 