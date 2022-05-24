Type: ProjectM.Sequencer.ScreenShakeNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: GUID
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ScreenShakeComponent
		Type: ScreenShakeComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseMinRange_Override
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MinRange_Override
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: UseMaxRange_Override
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MaxRange_Override
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UseForce_Override
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Force_Override
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: UseSideForce_Override
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SideForce_Override
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: AddGameObjectReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

		Parameter 0:
			Name: references
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x02E5AA70
		Ram Offset 0x182e5bc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x02E5A9A0
		Ram Offset 0x182e5bba0
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02E5AB20
		Ram Offset 0x182e5bd20
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
