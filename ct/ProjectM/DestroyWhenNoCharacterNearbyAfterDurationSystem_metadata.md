Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem/CheckDestroyJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_13
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242B710
		Ram Offset 0x18242c910
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242B8C0
		Ram Offset 0x18242cac0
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
		File Offset 0x0242B660
		Ram Offset 0x18242c860
		Virtual Method Slot: 4
