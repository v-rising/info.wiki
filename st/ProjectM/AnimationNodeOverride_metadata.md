Type: ProjectM.Sequencer.AnimationNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: AnimationCollection
		Type: ProjectM.AnimationCollection
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AnimationCollectionGuid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AnimationName
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UseLayerData_Override
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LayerData_Override
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData_Override>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: UseChestAimIk_Override
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ChestAimIk_Override
		Type: System.Boolean
		Offset in Defining Type: 0x51
		Has Default: False

	Field: UseAnimationType_Override
		Type: System.Boolean
		Offset in Defining Type: 0x52
		Has Default: False

	Field: AnimationType_Override
		Type: ProjectM.AnimationTypeEnum
		Offset in Defining Type: 0x54
		Has Default: False

	Field: UseBlendIn_Override
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BlendIn_Override
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: UseBlendOut_Override
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: BlendOut_Override
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: UseBlendOutIfRunning_Override
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: BlendOutIfRunning_Override
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: UseExitIfRunning_Override
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ExitIfRunning_Override
		Type: System.Boolean
		Offset in Defining Type: 0x71
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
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
		Return Type: ProjectM.Sequencer.AnimationNodeOverride
		File Offset 0x0492F7C0
		Ram Offset 0x1849303c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimationNodeOverride
		File Offset 0x0492F710
		Ram Offset 0x184930310
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0492F840
		Ram Offset 0x184930440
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
