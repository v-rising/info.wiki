Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/<>c__DisplayClass3_0
		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob

	Field: _ActivateVBloodAbilityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>ActivateVBloodAbilityJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>ActivateVBloodAbilityJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026EE140
		Ram Offset 0x1826ef340
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026EE1A0
		Ram Offset 0x1826ef3a0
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
		File Offset 0x026EDF70
		Ram Offset 0x1826ef170
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForActivateVBloodAbilityJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026EE360
		Ram Offset 0x1826ef560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 