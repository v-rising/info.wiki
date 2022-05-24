Type: ProjectM.PlayerTeleportCommandSystem:
	Base Class: 
		ProjectM.ConsoleCommandSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_0
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_1
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_2
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_3
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_4
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass8_0
		ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass14_0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_0_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_4_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_5_LambdaJob0
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_6_LambdaJob0

	Field: _SyncedServerDebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MousePosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ChunkWaypointQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>Allowed_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>Allowed_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_0_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_0_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_1_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_1_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_4_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_4_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_5_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_5_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_6_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__6_6_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Method: Initialize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A502A0
		Ram Offset 0x182a514a0
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A50560
		Ram Offset 0x182a51760
		Virtual Method Slot: 14

	Method: OnDestroyConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A51C60
		Ram Offset 0x182a52e60
		Virtual Method Slot: 15

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x02A4FB40
		Ram Offset 0x182a50d40
		Virtual Method Slot: 17

	Method: TeleportCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A51D20
		Ram Offset 0x182a52f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: who
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: where
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: worldPosX
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: worldPosY
			Type: System.Single
			Default Value: 
	Method: LogError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A504D0
		Ram Offset 0x182a516d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: TeleportToPlayer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A52740
		Ram Offset 0x182a53940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TeleportPlayerToMe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A523C0
		Ram Offset 0x182a535c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TeleportPlayerToMousePosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A52460
		Ram Offset 0x182a53660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TryGetUserNetworkIdByCharacterName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02A527E0
		Ram Offset 0x182a539e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: characterName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: networkIdOut
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: ChunkTeleport_Suggestions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4FD20
		Ram Offset 0x182a50f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionCollection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
		Parameter 1:
			Name: prefix
			Type: System.String
			Default Value: 
	Method: WaypointTeleport_Suggestions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A54080
		Ram Offset 0x182a55280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionCollection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
		Parameter 1:
			Name: prefix
			Type: System.String
			Default Value: 
	Method: TeleportToChunkWaypoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A52510
		Ram Offset 0x182a53710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: System.String
			Default Value: 
	Method: TeleportToNether:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A526F0
		Ram Offset 0x182a538f0
		Virtual Method Slot: 65535

	Method: PlayerTeleportCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A51C90
		Ram Offset 0x182a52e90
		Virtual Method Slot: 65535

	Method: GatherAllPlayersCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A50100
		Ram Offset 0x182a51300
		Virtual Method Slot: 65535

	Method: GatherAllPlayersExceptMeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A50190
		Ram Offset 0x182a51390
		Virtual Method Slot: 65535

	Method: GatherAllAlliesCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4FF50
		Ram Offset 0x182a51150
		Virtual Method Slot: 65535

	Method: GatherAllAlliesExceptMeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4FFE0
		Ram Offset 0x182a511e0
		Virtual Method Slot: 65535

	Method: GatherAllNonAlliesCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A50070
		Ram Offset 0x182a51270
		Virtual Method Slot: 65535

	Method: TeleportPlayerToChunkCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A522B0
		Ram Offset 0x182a534b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: System.String
			Default Value: 
	Method: TryParseTerrainChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02A529C0
		Ram Offset 0x182a53bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 19

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A50220
		Ram Offset 0x182a51420
		Virtual Method Slot: 20

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E29050
		Ram Offset 0x181e2a250
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A52B60
		Ram Offset 0x182a53d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A52DE0
		Ram Offset 0x182a53fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A531C0
		Ram Offset 0x182a543c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A53210
		Ram Offset 0x182a54410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A53260
		Ram Offset 0x182a54460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A533D0
		Ram Offset 0x182a545d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A53540
		Ram Offset 0x182a54740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A51040
		Ram Offset 0x182a52240
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A536B0
		Ram Offset 0x182a548b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A53840
		Ram Offset 0x182a54a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_0_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A539A0
		Ram Offset 0x182a54ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_1_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A53B00
		Ram Offset 0x182a54d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_4_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A53C60
		Ram Offset 0x182a54e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_5_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A53DC0
		Ram Offset 0x182a54fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_6_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A53F20
		Ram Offset 0x182a55120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_000001D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A50250
		Ram Offset 0x182a51450
		Virtual Method Slot: 65535
