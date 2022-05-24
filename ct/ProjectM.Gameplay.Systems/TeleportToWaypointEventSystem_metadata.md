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
		File Offset 0x0229E9E0
		Ram Offset 0x18229fbe0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229EBC0
		Ram Offset 0x18229fdc0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229EC00
		Ram Offset 0x18229fe00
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
		File Offset 0x0229E160
		Ram Offset 0x18229f360
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleTeleportToWaypointEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229F8F0
		Ram Offset 0x1822a0af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleTeleportToNetherEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229F760
		Ram Offset 0x1822a0960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleDebugTeleportToEntityEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229F440
		Ram Offset 0x1822a0640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleDebugTeleportToNetherEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229F5D0
		Ram Offset 0x1822a07d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_HandleTeleportToNetherEvents_RunWithoutJobSystem_00000E42$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229E110
		Ram Offset 0x18229f310
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleDebugTeleportToEntityEvents_RunWithoutJobSystem_00000E4B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229E070
		Ram Offset 0x18229f270
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleDebugTeleportToNetherEvents_RunWithoutJobSystem_00000E54$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229E0C0
		Ram Offset 0x18229f2c0
		Virtual Method Slot: 65535
