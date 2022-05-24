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
		File Offset 0x01171560
		Ram Offset 0x181172160
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01171820
		Ram Offset 0x181172420
		Virtual Method Slot: 14

	Method: OnDestroyConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01172F20
		Ram Offset 0x181173b20
		Virtual Method Slot: 15

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x01170E00
		Ram Offset 0x181171a00
		Virtual Method Slot: 17

	Method: TeleportCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01172FE0
		Ram Offset 0x181173be0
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
		File Offset 0x01171790
		Ram Offset 0x181172390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: TeleportToPlayer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01173A00
		Ram Offset 0x181174600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TeleportPlayerToMe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01173680
		Ram Offset 0x181174280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TeleportPlayerToMousePosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01173720
		Ram Offset 0x181174320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TryGetUserNetworkIdByCharacterName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01173AA0
		Ram Offset 0x1811746a0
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
		File Offset 0x01170FE0
		Ram Offset 0x181171be0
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
		File Offset 0x01175340
		Ram Offset 0x181175f40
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
		File Offset 0x011737D0
		Ram Offset 0x1811743d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: System.String
			Default Value: 
	Method: TeleportToNether:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011739B0
		Ram Offset 0x1811745b0
		Virtual Method Slot: 65535

	Method: PlayerTeleportCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01172F50
		Ram Offset 0x181173b50
		Virtual Method Slot: 65535

	Method: GatherAllPlayersCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011713C0
		Ram Offset 0x181171fc0
		Virtual Method Slot: 65535

	Method: GatherAllPlayersExceptMeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01171450
		Ram Offset 0x181172050
		Virtual Method Slot: 65535

	Method: GatherAllAlliesCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01171210
		Ram Offset 0x181171e10
		Virtual Method Slot: 65535

	Method: GatherAllAlliesExceptMeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011712A0
		Ram Offset 0x181171ea0
		Virtual Method Slot: 65535

	Method: GatherAllNonAlliesCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01171330
		Ram Offset 0x181171f30
		Virtual Method Slot: 65535

	Method: TeleportPlayerToChunkCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01173570
		Ram Offset 0x181174170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: System.String
			Default Value: 
	Method: TryParseTerrainChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01173C80
		Ram Offset 0x181174880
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x011714E0
		Ram Offset 0x1811720e0
		Virtual Method Slot: 20

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DC6FA0
		Ram Offset 0x180dc7ba0
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01173E20
		Ram Offset 0x181174a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011740A0
		Ram Offset 0x181174ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01174480
		Ram Offset 0x181175080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011744D0
		Ram Offset 0x1811750d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01174520
		Ram Offset 0x181175120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01174690
		Ram Offset 0x181175290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__6_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01174800
		Ram Offset 0x181175400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01172300
		Ram Offset 0x181172f00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01174970
		Ram Offset 0x181175570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01174B00
		Ram Offset 0x181175700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_0_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01174C60
		Ram Offset 0x181175860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_1_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01174DC0
		Ram Offset 0x1811759c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_4_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01174F20
		Ram Offset 0x181175b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_5_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01175080
		Ram Offset 0x181175c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_6_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011751E0
		Ram Offset 0x181175de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_000001D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01171510
		Ram Offset 0x181172110
		Virtual Method Slot: 65535
