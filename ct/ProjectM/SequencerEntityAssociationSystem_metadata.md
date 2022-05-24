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
		File Offset 0x01E49980
		Ram Offset 0x181e4ab80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idCounter
			Type: Unity.Collections.NativeReference`1<System.Int32>
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E49A00
		Ram Offset 0x181e4ac00
		Virtual Method Slot: 5

	Method: RemoveEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E49B00
		Ram Offset 0x181e4ad00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E49AA0
		Ram Offset 0x181e4aca0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
