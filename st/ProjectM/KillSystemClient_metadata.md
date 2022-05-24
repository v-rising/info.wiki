Type: ProjectM.KillSystemClient:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.KillSystemClient/<>c__DisplayClass0_0
		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents

	Field: <>AddDeadComponents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>AddDeadComponents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>RemoveDeadComponents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>RemoveDeadComponents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049DFE10
		Ram Offset 0x1849e0a10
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
		File Offset 0x049DFAE0
		Ram Offset 0x1849e06e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddDeadComponents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049E0160
		Ram Offset 0x1849e0d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveDeadComponents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049E0360
		Ram Offset 0x1849e0f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddDeadComponents_RunWithoutJobSystem_000008C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DFA40
		Ram Offset 0x1849e0640
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveDeadComponents_RunWithoutJobSystem_000008D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DFA90
		Ram Offset 0x1849e0690
		Virtual Method Slot: 65535
