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
		File Offset 0x04BBD250
		Ram Offset 0x184bbde50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BBD290
		Ram Offset 0x184bbde90
		Virtual Method Slot: 9

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BBD290
		Ram Offset 0x184bbde90
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BBD2C0
		Ram Offset 0x184bbdec0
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
		File Offset 0x04BBD1A0
		Ram Offset 0x184bbdda0
		Virtual Method Slot: 4
