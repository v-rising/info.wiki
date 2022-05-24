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
		File Offset 0x028E4A70
		Ram Offset 0x1828e5c70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028E4B10
		Ram Offset 0x1828e5d10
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
		File Offset 0x028E4870
		Ram Offset 0x1828e5a70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleServantMissionStartedEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028E4CF0
		Ram Offset 0x1828e5ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 