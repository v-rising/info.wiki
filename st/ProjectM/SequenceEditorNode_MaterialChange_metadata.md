Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceEditorNode_MaterialChange/MaterialChangeTypeEnum

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _OutputEntity
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _RendererTagMask
		Type: ProjectM.RendererTagMask
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Importance
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _AdditionalMaterial
		Type: System.Boolean
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: _CopyNormalMap
		Type: System.Boolean
		Offset in Defining Type: 0xC5
		Has Default: False

	Field: _CopyBaseMap
		Type: System.Boolean
		Offset in Defining Type: 0xC6
		Has Default: False

	Field: _ShadowCastingMode
		Type: UnityEngine.Rendering.ShadowCastingMode
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5660
		Ram Offset 0x184cb6260
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5730
		Ram Offset 0x184cb6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_OutputEntity:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_OutputEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Material:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: set_Material:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2D0
		Ram Offset 0x1818bbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Material
			Default Value: 
	Method: get_RendererTagMask:
		Accessibility: Public
		Return Type: ProjectM.RendererTagMask
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 65535

	Method: set_RendererTagMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2C0
		Ram Offset 0x1818bbec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.RendererTagMask
			Default Value: 
	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0010D6F0
		Ram Offset 0x18010e2f0
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCF90
		Ram Offset 0x1823cdb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AdditionalMaterial:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB84E0
		Ram Offset 0x184cb90e0
		Virtual Method Slot: 65535

	Method: set_AdditionalMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8560
		Ram Offset 0x184cb9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CopyNormalMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB8500
		Ram Offset 0x184cb9100
		Virtual Method Slot: 65535

	Method: set_CopyNormalMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8580
		Ram Offset 0x184cb9180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CopyBaseMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB84F0
		Ram Offset 0x184cb90f0
		Virtual Method Slot: 65535

	Method: set_CopyBaseMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8570
		Ram Offset 0x184cb9170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ShadowCastingMode:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.ShadowCastingMode
		File Offset 0x0010D670
		Ram Offset 0x18010e270
		Virtual Method Slot: 65535

	Method: set_ShadowCastingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F25F0
		Ram Offset 0x1819f31f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Rendering.ShadowCastingMode
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB8510
		Ram Offset 0x184cb9110
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB8450
		Ram Offset 0x184cb9050
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB84C0
		Ram Offset 0x184cb90c0
		Virtual Method Slot: 65535
