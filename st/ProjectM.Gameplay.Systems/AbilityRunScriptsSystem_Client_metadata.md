Type: ProjectM.AbilityRunScriptsSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityRunScriptsSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ClientScriptMapper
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01223D30
		Ram Offset 0x181224930
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01223D90
		Ram Offset 0x181224990
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01224000
		Ram Offset 0x181224c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castEnded
			Type: ProjectM.AbilityCastEndedEvent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01223BA0
		Ram Offset 0x1812247a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01224450
		Ram Offset 0x181225050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 