Type: ProjectM.Sequencer.SoundOutput:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SequenceEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Volume
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Pitch
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SoundParameterStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: LastFrameOutputIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Event
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: StopMode
		Type: ProjectM.Audio.StudioEventStopModeEnum
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: SoundParameterCount
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False
