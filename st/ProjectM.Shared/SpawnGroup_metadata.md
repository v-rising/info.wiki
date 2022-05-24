Type: ProjectM.SpawnGroup:
	Base Class: 
		Unity.Entities.ComponentSystemGroup

	Interfaces:

	Field: _QuerySpawned
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _QueryDisabled
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD6530
		Ram Offset 0x180bd7130
		Virtual Method Slot: 5

	Method: PlaybackSpawnBarrier:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD69A0
		Ram Offset 0x180bd75a0
		Virtual Method Slot: 65535

	Method: UpdateGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD6A00
		Ram Offset 0x180bd7600
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD6860
		Ram Offset 0x180bd7460
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD6C70
		Ram Offset 0x180bd7870
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
