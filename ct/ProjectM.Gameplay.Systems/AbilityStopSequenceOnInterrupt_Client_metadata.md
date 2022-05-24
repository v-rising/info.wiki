Type: ProjectM.AbilityStopSequenceOnInterrupt_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityStopSequenceOnInterrupt_Client/<>c__DisplayClass3_0
		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt

	Field: _SequencesToDestroy
		Type: Unity.Collections.NativeList`1<ProjectM.SequenceState>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>StopSequenceOnInterrupt_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>StopSequenceOnInterrupt_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026ED460
		Ram Offset 0x1826ee660
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026ED4C0
		Ram Offset 0x1826ee6c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026ED500
		Ram Offset 0x1826ee700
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
		File Offset 0x026ED230
		Ram Offset 0x1826ee430
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForStopSequenceOnInterrupt_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026ED720
		Ram Offset 0x1826ee920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_StopSequenceOnInterrupt_RunWithoutJobSystem_000001A1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026ED1E0
		Ram Offset 0x1826ee3e0
		Virtual Method Slot: 65535
