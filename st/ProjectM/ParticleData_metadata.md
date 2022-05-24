Type: ProjectM.Sequencer.ParticleData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Particles
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleOutput>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: VisualEffects
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LineRenderers
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Entities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B63E20
		Ram Offset 0x184b64a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B63AF0
		Ram Offset 0x184b646f0
		Virtual Method Slot: 65535

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B63B80
		Ram Offset 0x184b64780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Sequencer.ParticleData
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B63D90
		Ram Offset 0x184b64990
		Virtual Method Slot: 65535
