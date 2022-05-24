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
		File Offset 0x000CAA90
		Ram Offset 0x1800cb690
		Virtual Method Slot: 4

	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5660
		Ram Offset 0x184cb6260
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5730
		Ram Offset 0x184cb6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Rotation:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_Rotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParticleSystem:
		Accessibility: Public
		Return Type: UnityEngine.ParticleSystem
		File Offset 0x00824EC0
		Ram Offset 0x180825ac0
		Virtual Method Slot: 65535

	Method: set_ParticleSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BD990
		Ram Offset 0x1818be590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.ParticleSystem
			Default Value: 
	Method: get_Scale:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7590
		Ram Offset 0x184cb8190
		Virtual Method Slot: 65535

	Method: set_Scale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7660
		Ram Offset 0x184cb8260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_OutputEntity:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7640
		Ram Offset 0x184cb8240
		Virtual Method Slot: 65535

	Method: set_OutputEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7690
		Ram Offset 0x184cb8290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_VisualEffectParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
		File Offset 0x018BC6B0
		Ram Offset 0x1818bd2b0
		Virtual Method Slot: 65535

	Method: set_VisualEffectParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FCCEA0
		Ram Offset 0x181fcdaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
			Default Value: 
	Method: get_ParticleParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>
		File Offset 0x018BD370
		Ram Offset 0x1818bdf70
		Virtual Method Slot: 65535

	Method: set_ParticleParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCE60
		Ram Offset 0x1823cda60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>
			Default Value: 
	Method: get_LineRendererParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>
		File Offset 0x018BD380
		Ram Offset 0x1818bdf80
		Virtual Method Slot: 65535

	Method: set_LineRendererParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BD830
		Ram Offset 0x1818be430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>
			Default Value: 
	Method: get_HideOutsideVision:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011DD290
		Ram Offset 0x1811dde90
		Virtual Method Slot: 65535

	Method: set_HideOutsideVision:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8C20
		Ram Offset 0x184cb9820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB8B50
		Ram Offset 0x184cb9750
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB8BF0
		Ram Offset 0x184cb97f0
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
		File Offset 0x04CB86D0
		Ram Offset 0x184cb92d0
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB8770
		Ram Offset 0x184cb9370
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
		File Offset 0x04CB89B0
		Ram Offset 0x184cb95b0
		Virtual Method Slot: 65535
