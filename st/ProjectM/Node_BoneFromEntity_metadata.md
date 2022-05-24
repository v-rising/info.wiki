Type: ProjectM.Sequencer.Node_BoneFromEntity:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _OutputPositionName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _OutputRotationName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _RequestIndexName
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Bone
		Type: Stunlock.Sequencer.HybridBoneEnum
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D110D0
		Ram Offset 0x184d11cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outputPosition
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: outputRotation
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: requestIndex
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: bone
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D11050
		Ram Offset 0x184d11c50
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D10B10
		Ram Offset 0x184d11710
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 1:
			Name: graphWriter
			Type: Stunlock.Sequencer.GraphWriter
			Default Value: 
	Method: Function:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D10DE0
		Ram Offset 0x184d119e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 2:
			Name: boneRequests
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest>
			Default Value: 
		Parameter 3:
			Name: boneResults
			Type: Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld>
			Default Value: 
		Parameter 4:
			Name: getLocalToWorld
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
			Default Value: 
		Parameter 5:
			Name: playbackType
			Type: Stunlock.Sequencer.GraphPlaybackType
			Default Value: 