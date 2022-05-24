Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/<>c__DisplayClass4_0
		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>HandleEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>HandleEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047B79E0
		Ram Offset 0x1847b85e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047B7B10
		Ram Offset 0x1847b8710
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047B7580
		Ram Offset 0x1847b8180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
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
		File Offset 0x047B7770
		Ram Offset 0x1847b8370
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047B7C70
		Ram Offset 0x1847b8870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_HandleEvent_LambdaJob0_RunWithoutJobSystem_00000771$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B7720
		Ram Offset 0x1847b8320
		Virtual Method Slot: 65535
