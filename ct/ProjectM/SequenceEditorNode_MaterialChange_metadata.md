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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F20
		Ram Offset 0x18365a120
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FF0
		Ram Offset 0x18365a1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_OutputEntity:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_OutputEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Material:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: set_Material:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D10
		Ram Offset 0x180c86f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Material
			Default Value: 
	Method: get_RendererTagMask:
		Accessibility: Public
		Return Type: ProjectM.RendererTagMask
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 65535

	Method: set_RendererTagMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C863F0
		Ram Offset 0x180c875f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.RendererTagMask
			Default Value: 
	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00E22F60
		Ram Offset 0x180e24160
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E230E0
		Ram Offset 0x180e242e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AdditionalMaterial:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BDC0
		Ram Offset 0x18365cfc0
		Virtual Method Slot: 65535

	Method: set_AdditionalMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BE40
		Ram Offset 0x18365d040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CopyNormalMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BDE0
		Ram Offset 0x18365cfe0
		Virtual Method Slot: 65535

	Method: set_CopyNormalMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BE60
		Ram Offset 0x18365d060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CopyBaseMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BDD0
		Ram Offset 0x18365cfd0
		Virtual Method Slot: 65535

	Method: set_CopyBaseMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BE50
		Ram Offset 0x18365d050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ShadowCastingMode:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.ShadowCastingMode
		File Offset 0x00C862B0
		Ram Offset 0x180c874b0
		Virtual Method Slot: 65535

	Method: set_ShadowCastingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D20
		Ram Offset 0x180c86f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Rendering.ShadowCastingMode
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365BDF0
		Ram Offset 0x18365cff0
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0365BD30
		Ram Offset 0x18365cf30
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x0365BDA0
		Ram Offset 0x18365cfa0
		Virtual Method Slot: 65535
