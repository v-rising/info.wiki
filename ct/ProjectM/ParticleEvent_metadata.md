Type: ProjectM.Sequencer.ParticleEvent:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PrefabAssetIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BoundingSphereRadius
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CullingDuration
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: PositionParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RotationParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ScaleParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OutputEntityParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LineRenderers
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.LineRendererBlob>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VisualEffects
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.VisualEffectBlob>
		Offset in Defining Type: 0x28
		Has Default: False
