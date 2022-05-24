Type: ProjectM.Gameplay.CheckBadDestroyedSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _UnverifiedDestroyed
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EntityMetadataSystem
		Type: ProjectM.Gameplay.EntityMetadataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02944DB0
		Ram Offset 0x182945fb0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02944F80
		Ram Offset 0x182946180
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
