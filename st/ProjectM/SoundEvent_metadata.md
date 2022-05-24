Type: ProjectM.Sequencer.SoundEvent:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Event
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SoundPlayMode
		Type: ProjectM.Sequencer.SoundPlayModeEnum
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PositionParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CueOnStopParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ForceStopParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x24
		Has Default: False

	Field: VolumeParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PitchParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MinDistanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxDistanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Parameters
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.SoundParameterRuntime>
		Offset in Defining Type: 0x38
		Has Default: False
