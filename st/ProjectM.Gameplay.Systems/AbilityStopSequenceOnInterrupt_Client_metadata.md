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
		File Offset 0x00EC3190
		Ram Offset 0x180ec3d90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EC31F0
		Ram Offset 0x180ec3df0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EC3230
		Ram Offset 0x180ec3e30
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
		File Offset 0x00EC2F60
		Ram Offset 0x180ec3b60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForStopSequenceOnInterrupt_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EC3450
		Ram Offset 0x180ec4050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_StopSequenceOnInterrupt_RunWithoutJobSystem_000001A1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EC2F10
		Ram Offset 0x180ec3b10
		Virtual Method Slot: 65535
