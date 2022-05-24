Type: ProjectM.StunAnalytics:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.StunAnalytics/<Initialize>d__19

	Static Field: PROGRESSION_UNLOCKED_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_progression_unlocked

	Static Field: ACHIEVEMENT_UNLOCKED_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_achievement_unlocked

	Static Field: VBLOOD_KILLED_PLAYER_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_vblood_killed_player

	Static Field: PLAYER_KILLED_VBLOOD_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_player_killed_vblood

	Static Field: PLAYER_KILLED_PLAYER_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_player_killed_player

	Static Field: BUILDING_PLACED_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_building_placed

	Static Field: CHUNK_IDENTIFIER_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_chunk_identifier

	Static Field: POS_X_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_pos_x

	Static Field: POS_Z_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_pox_z

	Static Field: GAME_MODE_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_game_mode

	Static Field: PROGRESSION_NAME_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_progression_name

	Static Field: ACHIEVEMENT_NAME_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_achievement_name

	Static Field: BUILDING_NAME_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_building_name

	Static Field: UNIT_NAME_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_unit_name

	Static Field: KILLED_ARG_ID
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: sls_killed

	Method: get_Enabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C20F70
		Ram Offset 0x182c22170
		Virtual Method Slot: 65535

	Method: get_Environment:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02C20FA0
		Ram Offset 0x182c221a0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1FD00
		Ram Offset 0x182c20f00
		Virtual Method Slot: 65535

	Method: OptOut:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C1FDD0
		Ram Offset 0x182c20fd0
		Virtual Method Slot: 65535

	Method: SendUnlockProgressionEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C20610
		Ram Offset 0x182c21810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: unlockID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SendAchievementEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1FEB0
		Ram Offset 0x182c210b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: achievement
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SendVBloodKilledPlayerEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C20950
		Ram Offset 0x182c21b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: unitPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SendPlayerKilledVBloodEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C205C0
		Ram Offset 0x182c217c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: unitPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SendPlayerKilledPlayerEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C20480
		Ram Offset 0x182c21680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: killed
			Type: System.Boolean
			Default Value: 
	Method: SendBuildingPlacedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C20080
		Ram Offset 0x182c21280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: buildingPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SendVBloodKillEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C207E0
		Ram Offset 0x182c219e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: unitPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: eventId
			Type: System.String
			Default Value: 
	Method: SendEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C20250
		Ram Offset 0x182c21450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: args
			Type: System.Collections.Generic.Dictionary`2<System.String, System.Object>
			Default Value: 
	Method: DebugLogEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1F800
		Ram Offset 0x182c20a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: args
			Type: System.Collections.Generic.Dictionary`2<System.String, System.Object>
			Default Value: 
	Method: TryGetCurrentPosition:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C20C60
		Ram Offset 0x182c21e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: result
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: TryGetCurrentChunkIdentifier:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C209A0
		Ram Offset 0x182c21ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.String
			Default Value: 
	Method: TryGetGameMode:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C20DA0
		Ram Offset 0x182c21fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.String
			Default Value: 
	Method: GetChunkIdentifier:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02C1FA70
		Ram Offset 0x182c20c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 