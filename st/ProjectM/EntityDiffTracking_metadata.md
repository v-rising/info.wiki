Type: ProjectM.EntityDiffTracking:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.EntityDiffTracking/State
		ProjectM.EntityDiffTracking/<>c__DisplayClass5_0
		ProjectM.EntityDiffTracking/<>c

	Static Field: _States
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.World,ProjectM.EntityDiffTracking/State>
		Offset in Defining Type: 0x7519CFC
		Has Default: False

	Method: Start:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A38AD0
		Ram Offset 0x184a396d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: Dump:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A386F0
		Ram Offset 0x184a392f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: End:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A387E0
		Ram Offset 0x184a393e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: AppendEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A37900
		Ram Offset 0x184a38500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: builder
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: entities
			Type: System.Collections.Generic.List`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: DumpInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A38290
		Ram Offset 0x184a38e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: GetEntities:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		File Offset 0x04A38960
		Ram Offset 0x184a39560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Bump:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007047C0
		Ram Offset 0x1807053c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dictionary
			Type: System.Collections.Generic.Dictionary`2<T, System.Int32>
			Default Value: 
		Parameter 1:
			Name: item
			Type: T
			Default Value: 
	Method: ArchetypeToString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04A38070
		Ram Offset 0x184a38c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: archetype
			Type: Unity.Entities.EntityArchetype
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A38C70
		Ram Offset 0x184a39870
		Virtual Method Slot: 65535
