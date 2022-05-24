Type: Stunlock.Sequencer.GraphBuilder:
	Base Class: 
		System.Object

	Interfaces:

	Field: <DurationParameterGuid>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <TimeParameterGuid>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Nodes
		Type: System.Collections.Generic.List`1<Stunlock.Sequencer.GraphNodeBase>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DebugNodes
		Type: System.Collections.Generic.List`1<Stunlock.Sequencer.DebugGraphNode>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_DurationParameterGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_DurationParameterGuid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TimeParameterGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_TimeParameterGuid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DebugNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Stunlock.Sequencer.DebugGraphNode>
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A720
		Ram Offset 0x181f9b920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: durationParameterGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: timeParameterGuid
			Type: System.String
			Default Value: 
	Method: AddNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A1E0
		Ram Offset 0x181f9b3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: Stunlock.Sequencer.GraphNodeBase
			Default Value: 
	Method: AddDebugNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A170
		Ram Offset 0x181f9b370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: Stunlock.Sequencer.DebugGraphNode
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A240
		Ram Offset 0x181f9b440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: programBuffer
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.GraphProgramElement>
			Default Value: 
		Parameter 1:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 2:
			Name: sequenceName
			Type: System.String
			Default Value: 