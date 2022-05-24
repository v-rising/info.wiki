Type: ProjectM.AggroDamageHistorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AggroDamageHistorySystem/<>c__DisplayClass2_0
		ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>RemoveOld_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>RemoveOld_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026888D0
		Ram Offset 0x182689ad0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02688920
		Ram Offset 0x182689b20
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
		File Offset 0x02688660
		Ram Offset 0x182689860
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRemoveOld_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02688AA0
		Ram Offset 0x182689ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RemoveOld_RunWithoutJobSystem_00000010$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02688610
		Ram Offset 0x182689810
		Virtual Method Slot: 65535
