Type: ProjectM.Sequencer.SoundData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Sounds
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundOutput>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Parameters
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Entities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E28490
		Ram Offset 0x181e29690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E28250
		Ram Offset 0x181e29450
		Virtual Method Slot: 65535

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E282D0
		Ram Offset 0x181e294d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Sequencer.SoundData
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E28410
		Ram Offset 0x181e29610
		Virtual Method Slot: 65535
