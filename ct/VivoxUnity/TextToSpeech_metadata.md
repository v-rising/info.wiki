Type: VivoxUnity.Private.TextToSpeech:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.ITextToSpeech
		System.ComponentModel.INotifyPropertyChanged

	Nested Types:
		VivoxUnity.Private.TextToSpeech/<>c__DisplayClass29_0

	Field: _client
		Type: VivoxUnity.Client
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ttsAvailableVoices
		Type: System.Collections.Generic.List`1<VivoxUnity.ITTSVoice>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ttsCurrentVoice
		Type: VivoxUnity.Private.TTSVoice
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ttsMessages
		Type: VivoxUnity.Private.TTSMessageQueue
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x034946E0
		Ram Offset 0x1834958e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.Client
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03493CB0
		Ram Offset 0x183494eb0
		Virtual Method Slot: 1

	Method: InstanceOnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03494360
		Ram Offset 0x183495560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleTTSInjectionStarted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03494140
		Ram Offset 0x183495340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleTTSInjectionEnded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03493DF0
		Ram Offset 0x183494ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleTTSInjectionFailed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03493F60
		Ram Offset 0x183495160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494870
		Ram Offset 0x183495a70
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494910
		Ram Offset 0x183495b10
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: GetTTSMessageFromEvt:
		Accessibility: Assembly
		Return Type: VivoxUnity.TTSMessage
		File Offset 0x03493D10
		Ram Offset 0x183494f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: utteranceId
			Type: System.UInt32
			Default Value: 
	Method: CleanupTTS:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03493BD0
		Ram Offset 0x183494dd0
		Virtual Method Slot: 65535
