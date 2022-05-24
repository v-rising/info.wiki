Type: ProjectM.Sequencer.GraphNodeInSocket:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.Sequencer.IGraphNodeSocket

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _SocketType
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DefaultValue
		Type: Stunlock.Sequencer.SocketDefaultValue
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _Connection
		Type: ProjectM.Sequencer.GraphSocketConnection
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Node
		Type: ProjectM.Sequencer.SequenceGraphNode
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 6

	Method: SetGuidOverride:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: get_Connection:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphSocketConnection
		File Offset 0x01F9AAD0
		Ram Offset 0x181f9bcd0
		Virtual Method Slot: 65535

	Method: get_SocketType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 4

	Method: set_SocketType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC80
		Ram Offset 0x181f9be80
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: get_DefaultValue:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.SocketDefaultValue
		File Offset 0x01F9AAE0
		Ram Offset 0x181f9bce0
		Virtual Method Slot: 65535

	Method: set_DefaultValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABE0
		Ram Offset 0x181f9bde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
	Method: get_HasConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01F9AB90
		Ram Offset 0x181f9bd90
		Virtual Method Slot: 65535

	Method: get_Node:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A9C0
		Ram Offset 0x181f9bbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A940
		Ram Offset 0x181f9bb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: ProjectM.Sequencer.GraphSocketConnection
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A960
		Ram Offset 0x181f9bb60
		Virtual Method Slot: 65535

	Method: get_Float1Value:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01F9AB00
		Ram Offset 0x181f9bd00
		Virtual Method Slot: 65535

	Method: set_Float1Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC00
		Ram Offset 0x181f9be00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Float2Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01F9AB10
		Ram Offset 0x181f9bd10
		Virtual Method Slot: 65535

	Method: set_Float2Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC10
		Ram Offset 0x181f9be10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: get_Float3Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01F9AB20
		Ram Offset 0x181f9bd20
		Virtual Method Slot: 65535

	Method: set_Float3Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC20
		Ram Offset 0x181f9be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: get_Float4Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4
		File Offset 0x01F9AB60
		Ram Offset 0x181f9bd60
		Virtual Method Slot: 65535

	Method: set_Float4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC50
		Ram Offset 0x181f9be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: get_Int1Value:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01F9AAC0
		Ram Offset 0x181f9bcc0
		Virtual Method Slot: 65535

	Method: set_Int1Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABD0
		Ram Offset 0x181f9bdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Int2Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01F9AAF0
		Ram Offset 0x181f9bcf0
		Virtual Method Slot: 65535

	Method: set_Int2Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABF0
		Ram Offset 0x181f9bdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: get_Int3Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int3
		File Offset 0x01F9AB20
		Ram Offset 0x181f9bd20
		Virtual Method Slot: 65535

	Method: set_Int3Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AC20
		Ram Offset 0x181f9be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int3
			Default Value: 
	Method: get_Int4Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int4
		File Offset 0x01F9AAE0
		Ram Offset 0x181f9bce0
		Virtual Method Slot: 65535

	Method: set_Int4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABE0
		Ram Offset 0x181f9bde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int4
			Default Value: 
	Method: get_EntityValue:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01F9AAF0
		Ram Offset 0x181f9bcf0
		Virtual Method Slot: 65535

	Method: set_EntityValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABF0
		Ram Offset 0x181f9bdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: get_BoneValue:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.HybridBoneEnum
		File Offset 0x01F9AAC0
		Ram Offset 0x181f9bcc0
		Virtual Method Slot: 65535

	Method: set_BoneValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9ABD0
		Ram Offset 0x181f9bdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 