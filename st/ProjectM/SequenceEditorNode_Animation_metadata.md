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
		File Offset 0x000CAA90
		Ram Offset 0x1800cb690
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
	Method: get_Importance:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_AnimationType:
		Accessibility: Public
		Return Type: ProjectM.AnimationTypeEnum
		File Offset 0x019F4180
		Ram Offset 0x1819f4d80
		Virtual Method Slot: 65535

	Method: set_AnimationType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F3FB0
		Ram Offset 0x1819f4bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationTypeEnum
			Default Value: 
	Method: get_BlendIn:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5440
		Ram Offset 0x184cb6040
		Virtual Method Slot: 65535

	Method: set_BlendIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5690
		Ram Offset 0x184cb6290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_BlendOut:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5480
		Ram Offset 0x184cb6080
		Virtual Method Slot: 65535

	Method: set_BlendOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB56D0
		Ram Offset 0x184cb62d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_BlendOutIfRunning:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5460
		Ram Offset 0x184cb6060
		Virtual Method Slot: 65535

	Method: set_BlendOutIfRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB56B0
		Ram Offset 0x184cb62b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ExitIfRunning:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB54A0
		Ram Offset 0x184cb60a0
		Virtual Method Slot: 65535

	Method: set_ExitIfRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB56F0
		Ram Offset 0x184cb62f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_AnimationLayers:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData>
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: set_AnimationLayers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F3FC0
		Ram Offset 0x1819f4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData>
			Default Value: 
	Method: get_AnimationCollection:
		Accessibility: Public
		Return Type: ProjectM.AnimationCollection
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: set_AnimationCollection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2D0
		Ram Offset 0x1818bbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationCollection
			Default Value: 
	Method: get_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 65535

	Method: set_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2C0
		Ram Offset 0x1818bbec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AnimationName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00824EE0
		Ram Offset 0x180825ae0
		Virtual Method Slot: 65535

	Method: set_AnimationName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D824B0
		Ram Offset 0x180d830b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AnimationScaleMode:
		Accessibility: Public
		Return Type: ProjectM.AnimationScaleModeEnum
		File Offset 0x0010D6F0
		Ram Offset 0x18010e2f0
		Virtual Method Slot: 65535

	Method: set_AnimationScaleMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCF90
		Ram Offset 0x1823cdb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AnimationScaleModeEnum
			Default Value: 
	Method: get_CanPlayMultipleTimes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A00F70
		Ram Offset 0x181a01b70
		Virtual Method Slot: 65535

	Method: set_CanPlayMultipleTimes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A010B0
		Ram Offset 0x181a01cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_UseChestAimIk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB5680
		Ram Offset 0x184cb6280
		Virtual Method Slot: 65535

	Method: set_UseChestAimIk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5750
		Ram Offset 0x184cb6350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PreviewPrefab:
		Accessibility: Public
		Return Type: ProjectM.Hybrid.HybridModelAnimationComponent
		File Offset 0x00D79D40
		Ram Offset 0x180d7a940
		Virtual Method Slot: 65535

	Method: set_PreviewPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A140
		Ram Offset 0x180d7ad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB5610
		Ram Offset 0x184cb6210
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB54C0
		Ram Offset 0x184cb60c0
		Virtual Method Slot: 5

	Method: TryGetAnimationDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB5340
		Ram Offset 0x184cb5f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: duration
			Type: System.Single
			Default Value: 
	Method: GetAnimationClip:
		Accessibility: Public
		Return Type: UnityEngine.AnimationClip
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB52F0
		Ram Offset 0x184cb5ef0
		Virtual Method Slot: 10

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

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
		File Offset 0x04CB53B0
		Ram Offset 0x184cb5fb0
		Virtual Method Slot: 65535
