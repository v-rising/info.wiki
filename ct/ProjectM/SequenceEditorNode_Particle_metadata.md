Type: ProjectM.Sequencer.SequenceEditorNode_Particle:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Position
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Rotation
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _OutputEntity
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _Scale
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ParticleSystem
		Type: UnityEngine.ParticleSystem
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _Duration
		Type: System.Single
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _HideOutsideVision
		Type: System.Boolean
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: _VisualEffectParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _ParticleParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _LineRendererParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>
		Offset in Defining Type: 0x100
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
		Virtual Method Slot: 4

	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F20
		Ram Offset 0x18365a120
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FF0
		Ram Offset 0x18365a1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Rotation:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_Rotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParticleSystem:
		Accessibility: Public
		Return Type: UnityEngine.ParticleSystem
		File Offset 0x00C86220
		Ram Offset 0x180c87420
		Virtual Method Slot: 65535

	Method: set_ParticleSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D00
		Ram Offset 0x180c86f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.ParticleSystem
			Default Value: 
	Method: get_Scale:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AE60
		Ram Offset 0x18365c060
		Virtual Method Slot: 65535

	Method: set_Scale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AF40
		Ram Offset 0x18365c140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_OutputEntity:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AF20
		Ram Offset 0x18365c120
		Virtual Method Slot: 65535

	Method: set_OutputEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AF70
		Ram Offset 0x18365c170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_VisualEffectParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
		File Offset 0x00E22C40
		Ram Offset 0x180e23e40
		Virtual Method Slot: 65535

	Method: set_VisualEffectParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E22FA0
		Ram Offset 0x180e241a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
			Default Value: 
	Method: get_ParticleParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>
		File Offset 0x00E22C50
		Ram Offset 0x180e23e50
		Virtual Method Slot: 65535

	Method: set_ParticleParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E22FB0
		Ram Offset 0x180e241b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>
			Default Value: 
	Method: get_LineRendererParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>
		File Offset 0x01135300
		Ram Offset 0x181136500
		Virtual Method Slot: 65535

	Method: set_LineRendererParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034060F0
		Ram Offset 0x1834072f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>
			Default Value: 
	Method: get_HideOutsideVision:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02B0E340
		Ram Offset 0x182b0f540
		Virtual Method Slot: 65535

	Method: set_HideOutsideVision:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C550
		Ram Offset 0x18365d750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365C480
		Ram Offset 0x18365d680
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365C520
		Ram Offset 0x18365d720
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
		File Offset 0x0365C000
		Ram Offset 0x18365d200
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365C0A0
		Ram Offset 0x18365d2a0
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
		File Offset 0x0365C2E0
		Ram Offset 0x18365d4e0
		Virtual Method Slot: 65535
