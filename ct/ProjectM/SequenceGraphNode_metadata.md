Type: ProjectM.Sequencer.SequenceGraphNode:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Position
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InSockets
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _OutSockets
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SetInitialDefaults
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x036714B0
		Ram Offset 0x1836726b0
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E5DA0
		Ram Offset 0x1827e6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector2
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036713E0
		Ram Offset 0x1836725e0
		Virtual Method Slot: 5

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036714D0
		Ram Offset 0x1836726d0
		Virtual Method Slot: 6

	Method: get_InSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_OutSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03671330
		Ram Offset 0x183672530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: InitSockets:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0366B1D0
		Ram Offset 0x18366c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: outSize
			Type: System.Int32
			Default Value: 
	Method: GetDefaultValueByType:
		Accessibility: Family
		Return Type: Stunlock.Sequencer.SocketDefaultValue
		File Offset 0x036693A0
		Ram Offset 0x18366a5a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: TryGetCustomContent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03670DE0
		Ram Offset 0x183671fe0
		Virtual Method Slot: 8

		Parameter 0:
			Name: element
			Type: UnityEngine.UIElements.VisualElement
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ValidSocketInTypesAsList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<Stunlock.Sequencer.BlackboardRegisterType>
		File Offset 0x03670E00
		Ram Offset 0x183672000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: IsValidSocketType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0366B970
		Ram Offset 0x18366cb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: CanChangeSocketInTypes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036664A0
		Ram Offset 0x1836676a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: SetSocketType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0366F470
		Ram Offset 0x183670670
		Virtual Method Slot: 10

		Parameter 0:
			Name: socket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
		Parameter 1:
			Name: newSocketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: onChanges
			Type: System.Action`1<System.Collections.Generic.List`1<System.String>>
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03665CC0
		Ram Offset 0x183666ec0
		Virtual Method Slot: 11

		Parameter 0:
			Name: newSocketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03665E50
		Ram Offset 0x183667050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: onChanges
			Type: System.Action`1<System.Collections.Generic.List`1<System.String>>
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03665EF0
		Ram Offset 0x1836670f0
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: GetOverriddenInSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0366A430
		Ram Offset 0x18366b630
		Virtual Method Slot: 13

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: GetOverriddenOutSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0366A460
		Ram Offset 0x18366b660
		Virtual Method Slot: 14

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeOutSocket
			Default Value: 