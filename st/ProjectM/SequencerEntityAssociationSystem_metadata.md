Type: ProjectM.Sequencer.SequencerEntityAssociationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: FakeEntityToRealEntityMap
		Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: IdCounter
		Type: Unity.Collections.NativeReference`1<System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: CreateFakeEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x047F3FD0
		Ram Offset 0x1847f4bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idCounter
			Type: Unity.Collections.NativeReference`1<System.Int32>
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F4050
		Ram Offset 0x1847f4c50
		Virtual Method Slot: 5

	Method: RemoveEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F4150
		Ram Offset 0x1847f4d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F40F0
		Ram Offset 0x1847f4cf0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
