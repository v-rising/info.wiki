Type: ProjectM.Sequencer.SequencerParticle:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: State
		Type: ProjectM.Sequencer.ParticleState
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LocalScale
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False
