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
		File Offset 0x01DF4160
		Ram Offset 0x181df5360
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF4290
		Ram Offset 0x181df5490
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DF3D00
		Ram Offset 0x181df4f00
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DF3EF0
		Ram Offset 0x181df50f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DF43F0
		Ram Offset 0x181df55f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_HandleEvent_LambdaJob0_RunWithoutJobSystem_00000771$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF3EA0
		Ram Offset 0x181df50a0
		Virtual Method Slot: 65535
