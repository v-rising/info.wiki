Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnedThisFrame
		Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02945410
		Ram Offset 0x182946610
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02945550
		Ram Offset 0x182946750
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02945590
		Ram Offset 0x182946790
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
