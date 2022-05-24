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
		File Offset 0x022B9C90
		Ram Offset 0x1822bae90
		Virtual Method Slot: 5

	Method: PlaybackSpawnBarrier:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022BA100
		Ram Offset 0x1822bb300
		Virtual Method Slot: 65535

	Method: UpdateGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022BA160
		Ram Offset 0x1822bb360
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B9FC0
		Ram Offset 0x1822bb1c0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BA3D0
		Ram Offset 0x1822bb5d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
