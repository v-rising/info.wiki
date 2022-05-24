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
		File Offset 0x0147ECC0
		Ram Offset 0x18147f8c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0147EE20
		Ram Offset 0x18147fa20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0147EE60
		Ram Offset 0x18147fa60
		Virtual Method Slot: 13

	Method: CompleteAllAchievementsEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014792E0
		Ram Offset 0x181479ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: CompleteAllAchievements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01479340
		Ram Offset 0x181479f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockAllVBloods:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01486CA0
		Ram Offset 0x1814878a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockAllResearch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014865A0
		Ram Offset 0x1814871a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: UnlockVBloodFeatures:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014876D0
		Ram Offset 0x1814882d0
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
		File Offset 0x01479A60
		Ram Offset 0x18147a660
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
		File Offset 0x01481940
		Ram Offset 0x181482540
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
		File Offset 0x01482800
		Ram Offset 0x181483400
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
		File Offset 0x014872F0
		Ram Offset 0x181487ef0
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
		File Offset 0x01482700
		Ram Offset 0x181483300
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
		File Offset 0x0147BBC0
		Ram Offset 0x18147c7c0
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
		File Offset 0x01482E20
		Ram Offset 0x181483a20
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
		File Offset 0x01482410
		Ram Offset 0x181483010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ResetServerLogs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014826B0
		Ram Offset 0x1814832b0
		Virtual Method Slot: 65535

	Method: JumpToNextBloodMoon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0147B6C0
		Ram Offset 0x18147c2c0
		Virtual Method Slot: 65535

	Method: SetTimeOfDay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01483270
		Ram Offset 0x181483e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: evt
			Type: ProjectM.Network.SetTimeOfDayEvent
			Default Value: 
	Method: CompleteJournal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014798B0
		Ram Offset 0x18147a4b0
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
		File Offset 0x01482070
		Ram Offset 0x181482c70
		Virtual Method Slot: 65535

	Method: OverrideVampireAttackPower:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01481150
		Ram Offset 0x181481d50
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
		File Offset 0x01481D50
		Ram Offset 0x181482950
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
		File Offset 0x0147BD20
		Ram Offset 0x18147c920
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
		File Offset 0x01482CE0
		Ram Offset 0x1814838e0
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
		File Offset 0x0147BAE0
		Ram Offset 0x18147c6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
	Method: CrashEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0147A450
		Ram Offset 0x18147b050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromUserIndex
			Type: System.Int32
			Default Value: 
	Method: TrackVBloodDebugEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01484490
		Ram Offset 0x181485090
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
		File Offset 0x01483CA0
		Ram Offset 0x1814848a0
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
		File Offset 0x01483890
		Ram Offset 0x181484490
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
		File Offset 0x0147A7B0
		Ram Offset 0x18147b3b0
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
		File Offset 0x0147B160
		Ram Offset 0x18147bd60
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
		File Offset 0x0147A580
		Ram Offset 0x18147b180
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
		File Offset 0x014816F0
		Ram Offset 0x1814822f0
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
		File Offset 0x01481500
		Ram Offset 0x181482100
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
		File Offset 0x01478AE0
		Ram Offset 0x1814796e0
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
		File Offset 0x01478C40
		Ram Offset 0x181479840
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
		File Offset 0x01478920
		Ram Offset 0x181479520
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
		File Offset 0x014786A0
		Ram Offset 0x1814792a0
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
		File Offset 0x01479040
		Ram Offset 0x181479c40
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
		File Offset 0x01477CC0
		Ram Offset 0x1814788c0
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
		File Offset 0x01483760
		Ram Offset 0x181484360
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
		File Offset 0x01482F50
		Ram Offset 0x181483b50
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
		File Offset 0x01477A10
		Ram Offset 0x181478610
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01488810
		Ram Offset 0x181489410
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0147C5D0
		Ram Offset 0x18147d1d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485290
		Ram Offset 0x181485e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014853F0
		Ram Offset 0x181485ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485550
		Ram Offset 0x181486150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485E20
		Ram Offset 0x181486a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485F80
		Ram Offset 0x181486b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetTimeOfDay_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014860E0
		Ram Offset 0x181486ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCompleteJournal_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484DD0
		Ram Offset 0x1814859d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014859D0
		Ram Offset 0x1814865d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485B30
		Ram Offset 0x181486730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForResetCooldowns_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485CC0
		Ram Offset 0x1814868c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnDebugEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01486410
		Ram Offset 0x181487010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnCharmeableDebugEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01486240
		Ram Offset 0x181486e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGiveEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485100
		Ram Offset 0x181485d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCustomizationEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484F70
		Ram Offset 0x181485b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizeCustomizationEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01485840
		Ram Offset 0x181486440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizeCustomizationEvent2_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014856B0
		Ram Offset 0x1814862b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeHealthEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484AB0
		Ram Offset 0x1814856b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeDurabilityEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484920
		Ram Offset 0x181485520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeBloodEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484790
		Ram Offset 0x181485390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeVBloodEvent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01484C40
		Ram Offset 0x181485840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0_RunWithoutJobSystem_0000068A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B350
		Ram Offset 0x18147bf50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1_RunWithoutJobSystem_00000693$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B3A0
		Ram Offset 0x18147bfa0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2_RunWithoutJobSystem_0000069C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B3F0
		Ram Offset 0x18147bff0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob0_RunWithoutJobSystem_000006A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B530
		Ram Offset 0x18147c130
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob1_RunWithoutJobSystem_000006AE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B580
		Ram Offset 0x18147c180
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob2_RunWithoutJobSystem_000006B7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B5D0
		Ram Offset 0x18147c1d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob0_RunWithoutJobSystem_000006C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B440
		Ram Offset 0x18147c040
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob1_RunWithoutJobSystem_000006CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B490
		Ram Offset 0x18147c090
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob2_RunWithoutJobSystem_000006D5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B4E0
		Ram Offset 0x18147c0e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CrashEvent_LambdaJob0_RunWithoutJobSystem_000006DD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B300
		Ram Offset 0x18147bf00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnDebugEvent_LambdaJob0_RunWithoutJobSystem_000006E4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B670
		Ram Offset 0x18147c270
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0_RunWithoutJobSystem_000006ED$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0147B620
		Ram Offset 0x18147c220
		Virtual Method Slot: 65535
