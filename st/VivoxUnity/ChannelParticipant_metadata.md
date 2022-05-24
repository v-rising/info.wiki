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
		File Offset 0x01966370
		Ram Offset 0x181966f70
		Virtual Method Slot: 65535

	Method: set__internalMute:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x019669D0
		Ram Offset 0x1819675d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set__internalVolumeAdjustment:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01966A60
		Ram Offset 0x181967660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019661E0
		Ram Offset 0x181966de0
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
		File Offset 0x019662D0
		Ram Offset 0x181966ed0
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966380
		Ram Offset 0x181966f80
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_IsSelf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 8

	Method: get_Account:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 4

	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 5

	Method: get_SpeechDetected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0072EF30
		Ram Offset 0x18072fb30
		Virtual Method Slot: 9

	Method: set_SpeechDetected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966820
		Ram Offset 0x181967420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_IsMutedForAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019665F0
		Ram Offset 0x1819671f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_LocalMute:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01966370
		Ram Offset 0x181966f70
		Virtual Method Slot: 10

	Method: set_LocalMute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966680
		Ram Offset 0x181967280
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_InText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966560
		Ram Offset 0x181967160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_InAudio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019664D0
		Ram Offset 0x1819670d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_UnavailableCaptureDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019668B0
		Ram Offset 0x1819674b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_UnavailableRenderDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966940
		Ram Offset 0x181967540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_AudioEnergy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01966420
		Ram Offset 0x181967020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 