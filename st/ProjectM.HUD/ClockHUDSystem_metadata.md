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

	Field: _SingletonEntityQuery_LocalCharacter_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FFE20
		Ram Offset 0x181100a20
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FFF30
		Ram Offset 0x181100b30
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FFE80
		Ram Offset 0x181100a80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FFF90
		Ram Offset 0x181100b90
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
		File Offset 0x010FFD10
		Ram Offset 0x181100910
		Virtual Method Slot: 4
