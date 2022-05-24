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
		File Offset 0x0243FC90
		Ram Offset 0x182440e90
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
		File Offset 0x0243F960
		Ram Offset 0x182440b60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddDeadComponents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0243FFE0
		Ram Offset 0x1824411e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveDeadComponents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x024401E0
		Ram Offset 0x1824413e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddDeadComponents_RunWithoutJobSystem_000008C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243F8C0
		Ram Offset 0x182440ac0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveDeadComponents_RunWithoutJobSystem_000008D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243F910
		Ram Offset 0x182440b10
		Virtual Method Slot: 65535
