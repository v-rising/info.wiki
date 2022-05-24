Type: Stunlock.Sequencer.SequenceBlob:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: PlayInFlyMode
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EventMetaData
		Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.NodeMetaData>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: FlowEvents
		Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.FlowEventBlob>
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ParticleEvents
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.ParticleEvent>
		Offset in Defining Type: 0x14
		Has Default: False

	Field: AdditionalMaterialEvents
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.AdditionalMaterialEvent>
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ScreenShakes
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.ScreenShakeEvent>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AnimatorParameters
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.AnimatorParameterEvent>
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Animations
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.AnimationEvent>
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Sounds
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.SoundEvent>
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: Voices
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.VoiceEvent>
		Offset in Defining Type: 0x44
		Has Default: False

	Field: VolumeProfiles
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.VolumeProfileEvent>
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: MaterialChanges
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.MaterialChangeEvent>
		Offset in Defining Type: 0x54
		Has Default: False

	Field: MaterialProperties
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.MaterialPropertyEvent>
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ZoomModifiers
		Type: Unity.Entities.BlobArray`1<ProjectM.Sequencer.ZoomModifierEvent>
		Offset in Defining Type: 0x64
		Has Default: False

	Field: GraphDebugging
		Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.GraphDebugRegisterElement>
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: SequenceAssetGuid
		Type: Unity.Entities.BlobString
		Offset in Defining Type: 0x74
		Has Default: False
