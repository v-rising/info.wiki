Type: ProjectM.Sequencer.FullscreenEffectNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: GUID
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Profile
		Type: UnityEngine.Rendering.VolumeProfile
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseFadeIn_Override
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FadeIn_Override
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: UseFadeOut_Override
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FadeOut_Override
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UseWeight_Override
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Weight_Override
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: UseImportance_Override
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Importance_Override
		Type: System.Int32
		Offset in Defining Type: 0x54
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
		Return Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
		File Offset 0x048FD090
		Ram Offset 0x1848fdc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
		File Offset 0x048FCFD0
		Ram Offset 0x1848fdbd0
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x048FD130
		Ram Offset 0x1848fdd30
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
