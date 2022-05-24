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
		Offset in Defining Type: 0x74D878C
		Has Default: False

	Method: Start:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02501020
		Ram Offset 0x182502220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: Dump:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02500C40
		Ram Offset 0x182501e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: End:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02500D30
		Ram Offset 0x182501f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: AppendEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FFE50
		Ram Offset 0x182501050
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
		File Offset 0x025007E0
		Ram Offset 0x1825019e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: GetEntities:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		File Offset 0x02500EB0
		Ram Offset 0x1825020b0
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
		File Offset 0x01B87500
		Ram Offset 0x181b88700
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
		File Offset 0x025005C0
		Ram Offset 0x1825017c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: archetype
			Type: Unity.Entities.EntityArchetype
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025011C0
		Ram Offset 0x1825023c0
		Virtual Method Slot: 65535
