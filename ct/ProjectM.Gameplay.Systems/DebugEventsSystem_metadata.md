Type: ProjectM.DebugEventsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DebugEventsSystem/VBloodFeatureType
		ProjectM.DebugEventsSystem/Debug_ApplyBuffDelayed
		ProjectM.DebugEventsSystem/<>c__DisplayClass22_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass23_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass24_0
		ProjectM.DebugEventsSystem/<>c
		ProjectM.DebugEventsSystem/<>c__DisplayClass31_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass33_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass35_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass38_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass39_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass40_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass41_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass42_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass44_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass45_0
		ProjectM.DebugEventsSystem/<>c__DisplayClass46_0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CompleteJournal_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnDebugEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeVBloodEvent_LambdaJob0

	Static Field: ALL_FILTER
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Rand
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MovementSpeedModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>JumpToNextBloodMoon_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>SetTimeOfDay_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>CompleteJournal_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>CompleteJournal_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>ResetCooldowns_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>CrashEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <>SpawnDebugEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <>SpawnDebugEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>SpawnCharmeableDebugEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>SpawnCharmeableDebugEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>GiveEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: <>GiveEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>CustomizationEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x180
		Has Default: False

	Field: <>CustomizationEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x190
		Has Default: False

	Field: <>RandomizeCustomizationEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Field: <>RandomizeCustomizationEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <>RandomizeCustomizationEvent2_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: <>RandomizeCustomizationEvent2_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: <>ChangeHealthEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: <>ChangeHealthEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: <>ChangeDurabilityEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: <>ChangeDurabilityEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: <>ChangeBloodEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: <>ChangeBloodEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x208
		Has Default: False

	Field: <>ChangeVBloodEvent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x210
		Has Default: False

	Field: <>ChangeVBloodEvent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x220
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x238
		Has Default: False

	Field: _SingletonEntityQuery_SyncedServerDebugSettings_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _SingletonEntityQuery_SyncedServerDebugSettings_6
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x258
		Has Default: False

	Field: _SingletonEntityQuery_UnitTeam_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x268
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x278
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E471E0
		Ram Offset 0x182e483e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E47340
		Ram Offset 0x182e48540
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E47380
		Ram Offset 0x182e48580
		Virtual Method Slot: 13

	Method: CompleteAllAchievementsEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41800
		Ram Offset 0x182e42a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: CompleteAllAchievements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41860
		Ram Offset 0x182e42a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockAllVBloods:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4F1C0
		Ram Offset 0x182e503c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockAllResearch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4EAC0
		Ram Offset 0x182e4fcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockVBloodFeatures:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4FBF0
		Ram Offset 0x182e50df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: featureType
			Type: ProjectM.DebugEventsSystem/VBloodFeatureType
			Default Value: 
	Method: ControlUnit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41F80
		Ram Offset 0x182e43180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ControlDebugEvent
			Default Value: 
	Method: RenameUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E49E60
		Ram Offset 0x182e4b060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.RenameUserDebugEvent
			Default Value: 
	Method: SetControlMoveSpeed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4AD20
		Ram Offset 0x182e4bf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.SetControlMoveSpeedDebugEvent
			Default Value: 
	Method: UnlockRegion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4F810
		Ram Offset 0x182e50a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: RespawnAi:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4AC20
		Ram Offset 0x182e4be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.RespawnAiDebugEvent
			Default Value: 
	Method: LevelUp:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E440E0
		Ram Offset 0x182e452e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: SetLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4B340
		Ram Offset 0x182e4c540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: ResetLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4A930
		Ram Offset 0x182e4bb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ResetServerLogs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4ABD0
		Ram Offset 0x182e4bdd0
		Virtual Method Slot: 65535

	Method: JumpToNextBloodMoon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E43BE0
		Ram Offset 0x182e44de0
		Virtual Method Slot: 65535

	Method: SetTimeOfDay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4B790
		Ram Offset 0x182e4c990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: evt
			Type: ProjectM.Network.SetTimeOfDayEvent
			Default Value: 
	Method: CompleteJournal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41DD0
		Ram Offset 0x182e42fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: ResetCooldowns:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4A590
		Ram Offset 0x182e4b790
		Virtual Method Slot: 65535

	Method: OverrideVampireAttackPower:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E49670
		Ram Offset 0x182e4a870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.OverrideVampireAttackPowerDebugEvent
			Default Value: 
	Method: ReportStuckUnit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4A270
		Ram Offset 0x182e4b470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ReportStuckUnitDebugEvent
			Default Value: 
	Method: LogStuckUnitReport:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E44240
		Ram Offset 0x182e45440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: clientEvent
			Type: ProjectM.Network.ReportStuckUnitDebugEvent
			Default Value: 
	Method: SetDebugSetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4B200
		Ram Offset 0x182e4c400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.SetDebugSettingEvent
			Default Value: 
	Method: LatencyEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E44000
		Ram Offset 0x182e45200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
	Method: CrashEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E42970
		Ram Offset 0x182e43b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
	Method: TrackVBloodDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4C9B0
		Ram Offset 0x182e4dbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.TrackVBloodDebugEvent
			Default Value: 
		Parameter 2:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 4:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: SpawnDebugEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02E4C1C0
		Ram Offset 0x182e4d3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.SpawnDebugEvent
			Default Value: 
		Parameter 2:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: SpawnCharmeableDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4BDB0
		Ram Offset 0x182e4cfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.SpawnCharmeableDebugEvent
			Default Value: 
		Parameter 2:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: DestroyDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E42CD0
		Ram Offset 0x182e43ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.DestroyDebugEvent
			Default Value: 
		Parameter 2:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: GiveEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E43680
		Ram Offset 0x182e44880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.GiveDebugEvent
			Default Value: 
	Method: CustomizationEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E42AA0
		Ram Offset 0x182e43ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.CustomizationDebugEvent
			Default Value: 
	Method: RandomizeCustomizationEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E49C10
		Ram Offset 0x182e4ae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.RandomizeCustomizationDebugEvent
			Default Value: 
	Method: RandomizeCustomizationEvent2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E49A20
		Ram Offset 0x182e4ac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.RandomizeCustomization2DebugEvent
			Default Value: 
	Method: ChangeHealthEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41000
		Ram Offset 0x182e42200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ChangeHealthDebugEvent
			Default Value: 
	Method: ChangeHealthOfClosestToMouseEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41160
		Ram Offset 0x182e42360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent
			Default Value: 
	Method: ChangeDurabilityEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E40E40
		Ram Offset 0x182e42040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ChangeDurabilityDebugEvent
			Default Value: 
	Method: ChangeBloodEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E40BC0
		Ram Offset 0x182e41dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ChangeBloodDebugEvent
			Default Value: 
	Method: ChangeVBloodEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E41560
		Ram Offset 0x182e42760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.ChangeVBloodDebugEvent
			Default Value: 
	Method: CastAbilityServerDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E401E0
		Ram Offset 0x182e413e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.CastAbilityServerDebugEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: SetUserContentDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4BC80
		Ram Offset 0x182e4ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.SetUserContentDebugEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: SetMovementSpeed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E4B470
		Ram Offset 0x182e4c670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: from
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: ApplyBuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E3FF30
		Ram Offset 0x182e41130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: applyBuffDebugEvent
			Type: ProjectM.Network.ApplyBuffDebugEvent
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E50D30
		Ram Offset 0x182e51f30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02E44AF0
		Ram Offset 0x182e45cf0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D7B0
		Ram Offset 0x182e4e9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D910
		Ram Offset 0x182e4eb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4DA70
		Ram Offset 0x182e4ec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E340
		Ram Offset 0x182e4f540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E4A0
		Ram Offset 0x182e4f6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E600
		Ram Offset 0x182e4f800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCompleteJournal_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D2F0
		Ram Offset 0x182e4e4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4DEF0
		Ram Offset 0x182e4f0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E050
		Ram Offset 0x182e4f250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E1E0
		Ram Offset 0x182e4f3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnDebugEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E930
		Ram Offset 0x182e4fb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnCharmeableDebugEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4E760
		Ram Offset 0x182e4f960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGiveEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D620
		Ram Offset 0x182e4e820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCustomizationEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D490
		Ram Offset 0x182e4e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizeCustomizationEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4DD60
		Ram Offset 0x182e4ef60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizeCustomizationEvent2_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4DBD0
		Ram Offset 0x182e4edd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeHealthEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4CFD0
		Ram Offset 0x182e4e1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeDurabilityEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4CE40
		Ram Offset 0x182e4e040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeBloodEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4CCB0
		Ram Offset 0x182e4deb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeVBloodEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E4D160
		Ram Offset 0x182e4e360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0_RunWithoutJobSystem_0000068A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43870
		Ram Offset 0x182e44a70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1_RunWithoutJobSystem_00000693$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E438C0
		Ram Offset 0x182e44ac0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2_RunWithoutJobSystem_0000069C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43910
		Ram Offset 0x182e44b10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob0_RunWithoutJobSystem_000006A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43A50
		Ram Offset 0x182e44c50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob1_RunWithoutJobSystem_000006AE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43AA0
		Ram Offset 0x182e44ca0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob2_RunWithoutJobSystem_000006B7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43AF0
		Ram Offset 0x182e44cf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob0_RunWithoutJobSystem_000006C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43960
		Ram Offset 0x182e44b60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob1_RunWithoutJobSystem_000006CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E439B0
		Ram Offset 0x182e44bb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob2_RunWithoutJobSystem_000006D5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43A00
		Ram Offset 0x182e44c00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CrashEvent_LambdaJob0_RunWithoutJobSystem_000006DD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43820
		Ram Offset 0x182e44a20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnDebugEvent_LambdaJob0_RunWithoutJobSystem_000006E4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43B90
		Ram Offset 0x182e44d90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0_RunWithoutJobSystem_000006ED$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E43B40
		Ram Offset 0x182e44d40
		Virtual Method Slot: 65535
