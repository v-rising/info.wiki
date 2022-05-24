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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x0250A7C0
		Ram Offset 0x18250b3c0
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE95F0
		Ram Offset 0x180fea1f0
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
		File Offset 0x04CCDA20
		Ram Offset 0x184cce620
		Virtual Method Slot: 5

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCDAF0
		Ram Offset 0x184cce6f0
		Virtual Method Slot: 6

	Method: get_InSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_OutSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CCD970
		Ram Offset 0x184cce570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: InitSockets:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CC7810
		Ram Offset 0x184cc8410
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
		File Offset 0x04CC59E0
		Ram Offset 0x184cc65e0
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
		File Offset 0x04CCD420
		Ram Offset 0x184cce020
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
		File Offset 0x04CCD440
		Ram Offset 0x184cce040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: IsValidSocketType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CC7FB0
		Ram Offset 0x184cc8bb0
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
		File Offset 0x04CC2AE0
		Ram Offset 0x184cc36e0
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
		File Offset 0x04CCBAB0
		Ram Offset 0x184ccc6b0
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
		File Offset 0x04CC2300
		Ram Offset 0x184cc2f00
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
		File Offset 0x04CC2490
		Ram Offset 0x184cc3090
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
		File Offset 0x04CC2530
		Ram Offset 0x184cc3130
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
		File Offset 0x04CC6A70
		Ram Offset 0x184cc7670
		Virtual Method Slot: 13

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: GetOverriddenOutSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC6AA0
		Ram Offset 0x184cc76a0
		Virtual Method Slot: 14

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeOutSocket
			Default Value: 