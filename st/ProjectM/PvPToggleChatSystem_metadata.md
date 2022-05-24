Type: ProjectM.Shared.Systems.PvPToggleChatSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.PvPToggleChatSystem/<>c__DisplayClass4_0
		ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents

	Field: _ToggleEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RandomLocalizationKeys
		Type: RandomLocalizationKeys
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>HandleServantMissionStartedEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>HandleServantMissionStartedEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AEC110
		Ram Offset 0x184aecd10
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AEC1B0
		Ram Offset 0x184aecdb0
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
		File Offset 0x04AEBF10
		Ram Offset 0x184aecb10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleServantMissionStartedEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04AEC390
		Ram Offset 0x184aecf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 