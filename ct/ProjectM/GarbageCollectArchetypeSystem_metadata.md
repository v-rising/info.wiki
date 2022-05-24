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
		File Offset 0x0226DAD0
		Ram Offset 0x18226ecd0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0226DCE0
		Ram Offset 0x18226eee0
		Virtual Method Slot: 13

	Method: PerformChunkDefragmentationAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0226DDA0
		Ram Offset 0x18226efa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logResult
			Type: System.Boolean
			Default Value: 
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
