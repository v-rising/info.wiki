Type: ProjectM.GarbageCollectArchetypeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Stopwatch
		Type: System.Diagnostics.Stopwatch
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastIndexCollected
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LastChunkDefragmentationIndex
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _SceneTagMask
		Type: Unity.Entities.EntityQueryMask
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabMask
		Type: Unity.Entities.EntityQueryMask
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04904960
		Ram Offset 0x184905560
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04904B70
		Ram Offset 0x184905770
		Virtual Method Slot: 13

	Method: PerformChunkDefragmentationAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04904C30
		Ram Offset 0x184905830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logResult
			Type: System.Boolean
			Default Value: 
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
