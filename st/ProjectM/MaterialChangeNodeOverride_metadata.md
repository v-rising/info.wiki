Type: ProjectM.Sequencer.MaterialChangeNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: GUID
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Use_RenderMaskTagOverride
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RenderMaskTagOverride
		Type: ProjectM.RendererTagMask
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Use_ImportanceOverride
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ImportanceOverride
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Use_AdditionalMaterialOverride
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: AdditionalMaterialOverride
		Type: System.Boolean
		Offset in Defining Type: 0x51
		Has Default: False

	Field: Use_CopyNormalMapOverride
		Type: System.Boolean
		Offset in Defining Type: 0x52
		Has Default: False

	Field: CopyNormalMapOverride
		Type: System.Boolean
		Offset in Defining Type: 0x53
		Has Default: False

	Field: Use_CopyBaseMapOverride
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: CopyBaseMapOverride
		Type: System.Boolean
		Offset in Defining Type: 0x55
		Has Default: False

	Field: Use_ShadowCastingModeOverride
		Type: System.Boolean
		Offset in Defining Type: 0x56
		Has Default: False

	Field: ShadowCastingModeOverride
		Type: UnityEngine.Rendering.ShadowCastingMode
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
		Return Type: ProjectM.Sequencer.MaterialChangeNodeOverride
		File Offset 0x04C287B0
		Ram Offset 0x184c293b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04C28830
		Ram Offset 0x184c29430
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.MaterialChangeNodeOverride
		File Offset 0x04C28700
		Ram Offset 0x184c29300
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
