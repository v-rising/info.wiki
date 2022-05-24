Type: ProjectM.Sequencer.SequenceConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceConversionSystem/CreateData

	Field: Log
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SequencesToConvert
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SequencesAdded
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Method: AddSequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceGUID
		File Offset 0x04BFD2E0
		Ram Offset 0x184bfdee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: sequenceAsset
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
		Parameter 2:
			Name: overrideData
			Type: ProjectM.Sequencer.SequenceNodeOverrideData
			Default Value: 
	Method: AddSequenceWithCreatData:
		Accessibility: Public
		Return Type: ProjectM.SequenceGUID
		File Offset 0x04BFD250
		Ram Offset 0x184bfde50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: createData
			Type: ProjectM.Sequencer.SequenceConversionSystem/CreateData
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C036E0
		Ram Offset 0x184c042e0
		Virtual Method Slot: 13

	Method: ConvertSequenceAssetToSequenceBuilder:
		Accessibility: Private
		Return Type: Stunlock.Sequencer.SequenceBuilder
		File Offset 0x04C03070
		Ram Offset 0x184c03c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceAsset
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
		Parameter 1:
			Name: overrideData
			Type: ProjectM.Sequencer.SequenceNodeOverrideData
			Default Value: 
		Parameter 2:
			Name: creatorName
			Type: System.String
			Default Value: 
	Method: ConvertNodes:
		Accessibility: Private
		Return Type: Stunlock.Sequencer.SequencerEventBuilder
		File Offset 0x04BFD450
		Ram Offset 0x184bfe050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 2:
			Name: overrideData
			Type: ProjectM.Sequencer.SequenceNodeOverrideData
			Default Value: 
		Parameter 3:
			Name: creatorName
			Type: System.String
			Default Value: 
	Method: SetDurationData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C056F0
		Ram Offset 0x184c062f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 1:
			Name: outNode
			Type: Stunlock.Sequencer.SequencerEventBuilder
			Default Value: 
		Parameter 2:
			Name: sequenceNode
			Type: ProjectM.Sequencer.SequenceEditorNode_WithDuration
			Default Value: 
		Parameter 3:
			Name: overrideData
			Type: ProjectM.Sequencer.SequenceNodeOverride
			Default Value: 
	Method: ConvertParameter:
		Accessibility: Private
		Return Type: Stunlock.Sequencer.BlackboardParameterBuilder
		File Offset 0x04C02F50
		Ram Offset 0x184c03b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 1:
			Name: parameterValue
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
		Parameter 2:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: AddNodesRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BFA570
		Ram Offset 0x184bfb170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rootNode
			Type: ProjectM.Sequencer.SequenceEditorNode_Graph
			Default Value: 
		Parameter 1:
			Name: graphNode
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
		Parameter 2:
			Name: graphBuilder
			Type: Stunlock.Sequencer.GraphBuilder
			Default Value: 
		Parameter 3:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 4:
			Name: processedNodes
			Type: System.Collections.Generic.HashSet`1<System.String>
			Default Value: 
	Method: GetConnectionGuid:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04C03380
		Ram Offset 0x184c03f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inSocket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: AddDefaultValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BFA1B0
		Ram Offset 0x184bfadb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphBuilder
			Type: Stunlock.Sequencer.GraphBuilder
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: defaultValue
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
		Parameter 3:
			Name: socketGuid
			Type: System.String
			Default Value: 
	Method: LogIfRegisterIsMissing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C033C0
		Ram Offset 0x184c03fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: registerName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: sequenceAsset
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C05880
		Ram Offset 0x184c06480
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
