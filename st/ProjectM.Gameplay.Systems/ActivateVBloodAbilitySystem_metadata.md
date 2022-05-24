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
		File Offset 0x00EC3E70
		Ram Offset 0x180ec4a70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EC3ED0
		Ram Offset 0x180ec4ad0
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
		File Offset 0x00EC3CA0
		Ram Offset 0x180ec48a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForActivateVBloodAbilityJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EC4090
		Ram Offset 0x180ec4c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 