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
		File Offset 0x04BB3F10
		Ram Offset 0x184bb4b10
		Virtual Method Slot: 65535

	Method: get_Environment:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04BB3F40
		Ram Offset 0x184bb4b40
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB2CA0
		Ram Offset 0x184bb38a0
		Virtual Method Slot: 65535

	Method: OptOut:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BB2D70
		Ram Offset 0x184bb3970
		Virtual Method Slot: 65535

	Method: SendUnlockProgressionEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB35B0
		Ram Offset 0x184bb41b0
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
		File Offset 0x04BB2E50
		Ram Offset 0x184bb3a50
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
		File Offset 0x04BB38F0
		Ram Offset 0x184bb44f0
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
		File Offset 0x04BB3560
		Ram Offset 0x184bb4160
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
		File Offset 0x04BB3420
		Ram Offset 0x184bb4020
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
		File Offset 0x04BB3020
		Ram Offset 0x184bb3c20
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
		File Offset 0x04BB3780
		Ram Offset 0x184bb4380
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
		File Offset 0x04BB31F0
		Ram Offset 0x184bb3df0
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
		File Offset 0x04BB27A0
		Ram Offset 0x184bb33a0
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
		File Offset 0x04BB3C00
		Ram Offset 0x184bb4800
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
		File Offset 0x04BB3940
		Ram Offset 0x184bb4540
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
		File Offset 0x04BB3D40
		Ram Offset 0x184bb4940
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
		File Offset 0x04BB2A10
		Ram Offset 0x184bb3610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 