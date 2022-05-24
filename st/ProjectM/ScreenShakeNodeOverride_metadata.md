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
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x04BF3900
		Ram Offset 0x184bf4500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x04BF3830
		Ram Offset 0x184bf4430
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04BF39B0
		Ram Offset 0x184bf45b0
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
