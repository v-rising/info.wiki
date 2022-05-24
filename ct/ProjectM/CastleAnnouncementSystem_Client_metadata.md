Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent

	Field: _EventQueryBreach
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EventQueryAttacked
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EventQuerySiegeMaking
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>HandleCastleBreachedEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>HandleCastleBreachedEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>HandleSiegeMakingEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>HandleSiegeMakingEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>HandleCastleAttackedEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>HandleCastleAttackedEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DFE270
		Ram Offset 0x181dff470
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DFE2D0
		Ram Offset 0x181dff4d0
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
		File Offset 0x01DFDD20
		Ram Offset 0x181dfef20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleCastleBreachedEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DFEA00
		Ram Offset 0x181dffc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleSiegeMakingEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DFEB60
		Ram Offset 0x181dffd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleCastleAttackedEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DFE8A0
		Ram Offset 0x181dffaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 