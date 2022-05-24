Type: ProjectM.DeathEventListenerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DeathEventListenerSystem/OnKillCallResult
		ProjectM.DeathEventListenerSystem/OnDeathCallResult
		ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_0
		ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_1
		ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_2
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DeathEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GlobalDeathListenerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _OnKillListenerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _OnDeathListenerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _OnKillCalls
		Type: Unity.Collections.NativeList`1<ProjectM.DeathEventListenerSystem/OnKillCallResult>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _OnDeathCalls
		Type: Unity.Collections.NativeList`1<ProjectM.DeathEventListenerSystem/OnDeathCallResult>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B87D60
		Ram Offset 0x184b88960
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B87ED0
		Ram Offset 0x184b88ad0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B87F30
		Ram Offset 0x184b88b30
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
		File Offset 0x04B877F0
		Ram Offset 0x184b883f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B888C0
		Ram Offset 0x184b894c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B88A20
		Ram Offset 0x184b89620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B88B80
		Ram Offset 0x184b89780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000008F0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B87750
		Ram Offset 0x184b88350
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000008F9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B877A0
		Ram Offset 0x184b883a0
		Virtual Method Slot: 65535
