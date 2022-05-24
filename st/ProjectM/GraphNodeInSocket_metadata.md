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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 6

	Method: SetGuidOverride:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: get_Connection:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphSocketConnection
		File Offset 0x01532A90
		Ram Offset 0x181533690
		Virtual Method Slot: 65535

	Method: get_SocketType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 4

	Method: set_SocketType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F5E0
		Ram Offset 0x1848701e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: get_DefaultValue:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.SocketDefaultValue
		File Offset 0x011F87C0
		Ram Offset 0x1811f93c0
		Virtual Method Slot: 65535

	Method: set_DefaultValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F540
		Ram Offset 0x184870140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
	Method: get_HasConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0486F4F0
		Ram Offset 0x1848700f0
		Virtual Method Slot: 65535

	Method: get_Node:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F340
		Ram Offset 0x18486ff40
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
		File Offset 0x0486F2C0
		Ram Offset 0x18486fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: ProjectM.Sequencer.GraphSocketConnection
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F2E0
		Ram Offset 0x18486fee0
		Virtual Method Slot: 65535

	Method: get_Float1Value:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0486F460
		Ram Offset 0x184870060
		Virtual Method Slot: 65535

	Method: set_Float1Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F560
		Ram Offset 0x184870160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Float2Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x0486F470
		Ram Offset 0x184870070
		Virtual Method Slot: 65535

	Method: set_Float2Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F570
		Ram Offset 0x184870170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: get_Float3Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x0486F480
		Ram Offset 0x184870080
		Virtual Method Slot: 65535

	Method: set_Float3Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F580
		Ram Offset 0x184870180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: get_Float4Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4
		File Offset 0x0486F4C0
		Ram Offset 0x1848700c0
		Virtual Method Slot: 65535

	Method: set_Float4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F5B0
		Ram Offset 0x1848701b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: get_Int1Value:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0486F440
		Ram Offset 0x184870040
		Virtual Method Slot: 65535

	Method: set_Int1Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F530
		Ram Offset 0x184870130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Int2Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x0486F450
		Ram Offset 0x184870050
		Virtual Method Slot: 65535

	Method: set_Int2Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F550
		Ram Offset 0x184870150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: get_Int3Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int3
		File Offset 0x0486F480
		Ram Offset 0x184870080
		Virtual Method Slot: 65535

	Method: set_Int3Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F580
		Ram Offset 0x184870180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int3
			Default Value: 
	Method: get_Int4Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.int4
		File Offset 0x011F87C0
		Ram Offset 0x1811f93c0
		Virtual Method Slot: 65535

	Method: set_Int4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F540
		Ram Offset 0x184870140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int4
			Default Value: 
	Method: get_EntityValue:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0486F450
		Ram Offset 0x184870050
		Virtual Method Slot: 65535

	Method: set_EntityValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F550
		Ram Offset 0x184870150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: get_BoneValue:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.HybridBoneEnum
		File Offset 0x0486F440
		Ram Offset 0x184870040
		Virtual Method Slot: 65535

	Method: set_BoneValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F530
		Ram Offset 0x184870130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 