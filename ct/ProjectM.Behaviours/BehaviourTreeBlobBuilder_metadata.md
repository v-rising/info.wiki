Type: ProjectM.Behaviours.BehaviourTreeBlobBuilder:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData

	Field: Nodes
		Type: System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: AddNode:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x02692CB0
		Ram Offset 0x182693eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentNode
			Type: System.UInt16
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.Behaviours.BehaviourTreeNodeType
			Default Value: 
		Parameter 2:
			Name: blackboard
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: children
			Type: System.Collections.Generic.List`1<System.UInt16>
			Default Value: 
		Parameter 4:
			Name: referencedBehaviourTreeFields
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: CreateBlobAsset:
		Accessibility: Public
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Behaviours.BehaviourTreeBlob>
		File Offset 0x02692E60
		Ram Offset 0x182694060
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026933C0
		Ram Offset 0x1826945c0
		Virtual Method Slot: 65535
