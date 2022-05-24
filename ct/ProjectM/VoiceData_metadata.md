Type: ProjectM.Sequencer.VoiceData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Voices
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceEventOutput>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: VoiceInstances
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceInstance>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02724150
		Ram Offset 0x182725350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723F50
		Ram Offset 0x182725150
		Virtual Method Slot: 65535

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723FB0
		Ram Offset 0x1827251b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Sequencer.VoiceData
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027240F0
		Ram Offset 0x1827252f0
		Virtual Method Slot: 65535
