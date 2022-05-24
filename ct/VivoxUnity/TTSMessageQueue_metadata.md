Type: VivoxUnity.Private.TTSMessageQueue:
	Base Class: 
		System.Object

	Interfaces:
		System.Collections.Generic.IEnumerable`1<VivoxUnity.TTSMessage>
		System.Collections.IEnumerable

	Field: _messages
		Type: System.Collections.Generic.List`1<VivoxUnity.TTSMessage>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _parentTTS
		Type: VivoxUnity.Private.TextToSpeech
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BeforeMessageRemoved
		Type: System.EventHandler`1<VivoxUnity.ITTSMessageQueueEventArgs>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03493870
		Ram Offset 0x183494a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tts
			Type: VivoxUnity.Private.TextToSpeech
			Default Value: 
	Method: Cleanup:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x034935A0
		Ram Offset 0x1834947a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: VivoxUnity.TTSMessage
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<VivoxUnity.TTSMessage>
		File Offset 0x034937F0
		Ram Offset 0x1834949f0
		Virtual Method Slot: 4

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x034937F0
		Ram Offset 0x1834949f0
		Virtual Method Slot: 5
