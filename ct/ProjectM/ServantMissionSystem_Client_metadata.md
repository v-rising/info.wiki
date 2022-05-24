Type: ProjectM.Shared.Systems.ServantMissionSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0
		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents

	Static Field: MAX_FINISH_EVENT_HANDLE_FREQUENCY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MissionStartedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LastFinishEventHandleTime
		Type: System.Double
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>HandleServantMissionFinishedEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>HandleServantMissionFinishedEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>HandleServantMissionStartedEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>HandleServantMissionStartedEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E58680
		Ram Offset 0x181e59880
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E58790
		Ram Offset 0x181e59990
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E58E20
		Ram Offset 0x181e5a020
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E582E0
		Ram Offset 0x181e594e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleServantMissionFinishedEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E58B60
		Ram Offset 0x181e59d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleServantMissionStartedEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E58CC0
		Ram Offset 0x181e59ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 