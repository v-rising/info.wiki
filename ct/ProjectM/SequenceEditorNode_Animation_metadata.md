Type: ProjectM.Sequencer.SequenceEditorNode_Animation:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Importance
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _AnimationCollection
		Type: ProjectM.AnimationCollection
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _AnimationCollectionGuid
		Type: System.String
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _AnimationScaleMode
		Type: ProjectM.AnimationScaleModeEnum
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _AnimationLayers
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _AnimationName
		Type: System.String
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _CanPlayMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _UseChestAimIk
		Type: System.Boolean
		Offset in Defining Type: 0xD9
		Has Default: False

	Field: _AnimationType
		Type: ProjectM.AnimationTypeEnum
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: _BlendIn
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _BlendOut
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _BlendOutIfRunning
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _ExitIfRunning
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _PreviewPrefab
		Type: ProjectM.Hybrid.HybridModelAnimationComponent
		Offset in Defining Type: 0x140
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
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
	Method: get_Importance:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_AnimationType:
		Accessibility: Public
		Return Type: ProjectM.AnimationTypeEnum
		File Offset 0x00C87950
		Ram Offset 0x180c88b50
		Virtual Method Slot: 65535

	Method: set_AnimationType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87750
		Ram Offset 0x180c88950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationTypeEnum
			Default Value: 
	Method: get_BlendIn:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658D00
		Ram Offset 0x183659f00
		Virtual Method Slot: 65535

	Method: set_BlendIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658F50
		Ram Offset 0x18365a150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_BlendOut:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658D40
		Ram Offset 0x183659f40
		Virtual Method Slot: 65535

	Method: set_BlendOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658F90
		Ram Offset 0x18365a190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_BlendOutIfRunning:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658D20
		Ram Offset 0x183659f20
		Virtual Method Slot: 65535

	Method: set_BlendOutIfRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658F70
		Ram Offset 0x18365a170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ExitIfRunning:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658D60
		Ram Offset 0x183659f60
		Virtual Method Slot: 65535

	Method: set_ExitIfRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FB0
		Ram Offset 0x18365a1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_AnimationLayers:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData>
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: set_AnimationLayers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87760
		Ram Offset 0x180c88960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData>
			Default Value: 
	Method: get_AnimationCollection:
		Accessibility: Public
		Return Type: ProjectM.AnimationCollection
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: set_AnimationCollection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D10
		Ram Offset 0x180c86f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationCollection
			Default Value: 
	Method: get_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 65535

	Method: set_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C863F0
		Ram Offset 0x180c875f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AnimationName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C87940
		Ram Offset 0x180c88b40
		Virtual Method Slot: 65535

	Method: set_AnimationName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87740
		Ram Offset 0x180c88940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AnimationScaleMode:
		Accessibility: Public
		Return Type: ProjectM.AnimationScaleModeEnum
		File Offset 0x00E22F60
		Ram Offset 0x180e24160
		Virtual Method Slot: 65535

	Method: set_AnimationScaleMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E230E0
		Ram Offset 0x180e242e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationScaleModeEnum
			Default Value: 
	Method: get_CanPlayMultipleTimes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C94810
		Ram Offset 0x180c95a10
		Virtual Method Slot: 65535

	Method: set_CanPlayMultipleTimes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94970
		Ram Offset 0x180c95b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_UseChestAimIk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03658F40
		Ram Offset 0x18365a140
		Virtual Method Slot: 65535

	Method: set_UseChestAimIk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659010
		Ram Offset 0x18365a210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PreviewPrefab:
		Accessibility: Public
		Return Type: ProjectM.Hybrid.HybridModelAnimationComponent
		File Offset 0x023EE800
		Ram Offset 0x1823efa00
		Virtual Method Slot: 65535

	Method: set_PreviewPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EE8D0
		Ram Offset 0x1823efad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03658ED0
		Ram Offset 0x18365a0d0
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03658D80
		Ram Offset 0x183659f80
		Virtual Method Slot: 5

	Method: TryGetAnimationDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03658C00
		Ram Offset 0x183659e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: duration
			Type: System.Single
			Default Value: 
	Method: GetAnimationClip:
		Accessibility: Public
		Return Type: UnityEngine.AnimationClip
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x03658BB0
		Ram Offset 0x183659db0
		Virtual Method Slot: 10

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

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
		File Offset 0x03658C70
		Ram Offset 0x183659e70
		Virtual Method Slot: 65535
