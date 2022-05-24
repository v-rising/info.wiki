Type: ProjectM.Shared.ChunkSummaryBuilder:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId
		ProjectM.Shared.ChunkSummaryBuilder/NodeType
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData
		ProjectM.Shared.ChunkSummaryBuilder/ResourceData
		ProjectM.Shared.ChunkSummaryBuilder/ChildSummaryType
		ProjectM.Shared.ChunkSummaryBuilder/ChildGroupBuilder
		ProjectM.Shared.ChunkSummaryBuilder/<>c

	Field: _NodeCounter
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ParentStack
		Type: System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ParentObjects
		Type: System.Collections.Generic.HashSet`1<ProjectM.Shared.IChunkSummaryDataSource>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CurrentNode
		Type: ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RootNodes
		Type: System.Collections.Generic.List`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RawTreeNodes
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId,ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Remappings
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,UnityEngine.Object>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: StartChild:
		Accessibility: Public
		Return Type: ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId
		File Offset 0x013BDD80
		Ram Offset 0x1813be980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeType
			Type: ProjectM.Shared.ChunkSummaryBuilder/NodeType
			Default Value: 
		Parameter 1:
			Name: nodeIdentifier
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 
	Method: EndChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BD480
		Ram Offset 0x1813be080
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 4

	Method: ProcessChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BD540
		Ram Offset 0x1813be140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: quantity
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 
	Method: AddResourceProvider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013BD290
		Ram Offset 0x1813bde90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataSource
			Type: ProjectM.Shared.IChunkSummaryDataSource
			Default Value: 
		Parameter 1:
			Name: obj
			Type: UnityEngine.Object
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 
	Method: AdjustForRemapping:
		Accessibility: Public
		Return Type: TRemapping
		File Offset 0x0035DDA0
		Ram Offset 0x18035e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: original
			Type: TRemapping
			Default Value: 
	Method: RegisterRemapping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0035DE90
		Ram Offset 0x18035ea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: to
			Type: TRemapping
			Default Value: 
	Method: ProcessChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BD8A0
		Ram Offset 0x1813be4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkScene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: SetChildSummaryType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BDD60
		Ram Offset 0x1813be960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: summaryType
			Type: ProjectM.Shared.ChunkSummaryBuilder/ChildSummaryType
			Default Value: 
	Method: ProcessChildGroup:
		Accessibility: Public
		Return Type: ProjectM.Shared.ChunkSummaryBuilder/ChildGroupBuilder
		File Offset 0x013BD4E0
		Ram Offset 0x1813be0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupIdentifier
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: yieldType
			Type: ProjectM.Shared.ChunkSummaryBuilder/ChildSummaryType
			Default Value: 
		Parameter 2:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 1
	Method: AddProvidedResouce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BD020
		Ram Offset 0x1813bdc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resource
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: bestAmount
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 1
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BDF00
		Ram Offset 0x1813beb00
		Virtual Method Slot: 65535
