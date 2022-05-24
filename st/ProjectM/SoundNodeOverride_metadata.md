Type: ProjectM.Sequencer.SoundNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: Event
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseVolume_Override
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Volume_Override
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: UsePitch_Override
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Pitch_Override
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UseCueOnStop_Override
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CueOnStop_Override
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: UseForceStop_Override
		Type: System.Boolean
		Offset in Defining Type: 0x4A
		Has Default: False

	Field: ForceStop_Override
		Type: System.Boolean
		Offset in Defining Type: 0x4B
		Has Default: False

	Field: UseMinDistance_Override
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: MinDistance_Override
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: UseMaxDistance_Override
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: MaxDistance_Override
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: AddGameObjectReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

		Parameter 0:
			Name: references
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundNodeOverride
		File Offset 0x047E2BB0
		Ram Offset 0x1847e37b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundNodeOverride
		File Offset 0x047E2AF0
		Ram Offset 0x1847e36f0
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x047E2C50
		Ram Offset 0x1847e3850
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
