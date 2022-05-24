Type: ProjectM.AbilityRunScriptsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BEE840
		Ram Offset 0x182befa40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BEE8A0
		Ram Offset 0x182befaa0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BEEF60
		Ram Offset 0x182bf0160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castStartedEvent
			Type: ProjectM.AbilityCastStartedEvent
			Default Value: 
	Method: <OnUpdate>b__2_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BEF3A0
		Ram Offset 0x182bf05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castingState
			Type: ProjectM.AbilityIsCastingState
			Default Value: 
	Method: <OnUpdate>b__2_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BEF7E0
		Ram Offset 0x182bf09e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castFinished
			Type: ProjectM.AbilityCastFinishedEvent
			Default Value: 
	Method: <OnUpdate>b__2_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BEFC20
		Ram Offset 0x182bf0e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castEnded
			Type: ProjectM.AbilityCastEndedEvent
			Default Value: 
	Method: <OnUpdate>b__2_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF0070
		Ram Offset 0x182bf1270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castFinished
			Type: ProjectM.AbilityPostCastFinishedEvent
			Default Value: 
	Method: <OnUpdate>b__2_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF04B0
		Ram Offset 0x182bf16b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castEnded
			Type: ProjectM.AbilityPostCastEndedEvent
			Default Value: 
	Method: <OnUpdate>b__2_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF0900
		Ram Offset 0x182bf1b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityInterruptedEvent
			Type: ProjectM.AbilityInterruptedEvent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02BEDEF0
		Ram Offset 0x182bef0f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF0D40
		Ram Offset 0x182bf1f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF0EA0
		Ram Offset 0x182bf20a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF1000
		Ram Offset 0x182bf2200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF1160
		Ram Offset 0x182bf2360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF12C0
		Ram Offset 0x182bf24c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF1420
		Ram Offset 0x182bf2620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob6_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF1580
		Ram Offset 0x182bf2780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 