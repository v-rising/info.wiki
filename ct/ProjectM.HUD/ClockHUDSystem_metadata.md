Type: ProjectM.UI.ClockHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ClockParent
		Type: ProjectM.UI.ClockHUDParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A6C80
		Ram Offset 0x1829a7e80
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A6DF0
		Ram Offset 0x1829a7ff0
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A6D20
		Ram Offset 0x1829a7f20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A6E50
		Ram Offset 0x1829a8050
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
		File Offset 0x029A6B70
		Ram Offset 0x1829a7d70
		Virtual Method Slot: 4
