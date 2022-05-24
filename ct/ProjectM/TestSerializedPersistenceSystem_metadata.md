Type: ProjectM.TestSerializedPersistenceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _TestWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameBootstarp
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SingletonEntityQuery_TestPersistenceV2Save_30
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C2A2B0
		Ram Offset 0x182c2b4b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C2A2F0
		Ram Offset 0x182c2b4f0
		Virtual Method Slot: 9

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C2A2F0
		Ram Offset 0x182c2b4f0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C2A320
		Ram Offset 0x182c2b520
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
		File Offset 0x02C2A200
		Ram Offset 0x182c2b400
		Virtual Method Slot: 4
