Type: ProjectM.Audio.IdleAISoundBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: SoundEventEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SoundGuid
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x8
		Has Default: False

	Field: StopBehaviour
		Type: ProjectM.Audio.IdleSoundStopBehaviour
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StopMode
		Type: ProjectM.Audio.IdleAIStudioEventStopModeEnum
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: VolumeRatio
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PitchRatio
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Active
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False
