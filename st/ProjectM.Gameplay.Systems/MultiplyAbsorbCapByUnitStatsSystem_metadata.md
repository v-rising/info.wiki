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
		File Offset 0x00CD6EC0
		Ram Offset 0x180cd7ac0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CD6F10
		Ram Offset 0x180cd7b10
		Virtual Method Slot: 13

	Method: GetSiegeWeaponAbsorbCap:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00CD6D90
		Ram Offset 0x180cd7990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: siegeWeaponHealth
			Type: ProjectM.SiegeWeaponHealth
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CD6DE0
		Ram Offset 0x180cd79e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CD70D0
		Ram Offset 0x180cd7cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 