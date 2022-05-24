Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MultiplyAbsorbCapByUnitStatsSystem/<>c__DisplayClass2_0
		ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ServerGameSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0240EBF0
		Ram Offset 0x18240fdf0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0240EC40
		Ram Offset 0x18240fe40
		Virtual Method Slot: 13

	Method: GetSiegeWeaponAbsorbCap:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0240EAC0
		Ram Offset 0x18240fcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: siegeWeaponHealth
			Type: ProjectM.SiegeWeaponHealth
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
		File Offset 0x0240EB10
		Ram Offset 0x18240fd10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0240EE00
		Ram Offset 0x182410000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 