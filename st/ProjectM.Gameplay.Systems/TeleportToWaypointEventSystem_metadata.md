Type: ProjectM.TeleportToWaypointEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents

	Field: _TeleportToWaypointEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TeleportToNetherEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DebugTeleportToNetherEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DebugTeleportToEntityEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TeleportationRequestPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>HandleTeleportToWaypointEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>HandleTeleportToWaypointEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>HandleTeleportToNetherEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>HandleTeleportToNetherEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>HandleDebugTeleportToEntityEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>HandleDebugTeleportToEntityEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>HandleDebugTeleportToNetherEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>HandleDebugTeleportToNetherEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8A120
		Ram Offset 0x180b8ad20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8A300
		Ram Offset 0x180b8af00
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8A340
		Ram Offset 0x180b8af40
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
		File Offset 0x00B898A0
		Ram Offset 0x180b8a4a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleTeleportToWaypointEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8B030
		Ram Offset 0x180b8bc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleTeleportToNetherEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8AEA0
		Ram Offset 0x180b8baa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleDebugTeleportToEntityEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8AB80
		Ram Offset 0x180b8b780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleDebugTeleportToNetherEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8AD10
		Ram Offset 0x180b8b910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_HandleTeleportToNetherEvents_RunWithoutJobSystem_00000E42$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B89850
		Ram Offset 0x180b8a450
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleDebugTeleportToEntityEvents_RunWithoutJobSystem_00000E4B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B897B0
		Ram Offset 0x180b8a3b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleDebugTeleportToNetherEvents_RunWithoutJobSystem_00000E54$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B89800
		Ram Offset 0x180b8a400
		Virtual Method Slot: 65535
