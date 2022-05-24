Type: ProjectM.Sequencer.AnimatorParameterNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: GUID
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseParameterName_Override
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ParameterName_Override
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UseParameterType_Override
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ParameterType_Override
		Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
		Offset in Defining Type: 0x44
		Has Default: False

	Field: ParamterFloat_Override
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ParamterInt_Override
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ParamterBool_Override
		Type: System.Boolean
		Offset in Defining Type: 0x50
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
		Return Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
		File Offset 0x0492FDE0
		Ram Offset 0x1849309e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
		File Offset 0x0492FCF0
		Ram Offset 0x1849308f0
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0492FEA0
		Ram Offset 0x184930aa0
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
