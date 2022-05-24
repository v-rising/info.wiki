Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/<>c__DisplayClass4_0
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: FMOD_OUTRO_PARAMETER
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: global_combat_music_outro

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D52C60
		Ram Offset 0x182d53e60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D52D00
		Ram Offset 0x182d53f00
		Virtual Method Slot: 13

	Method: DestroyActiveSequenceIfExists:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D52A10
		Ram Offset 0x182d53c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: ProjectM.CombatMusicListener_Client
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D52A60
		Ram Offset 0x182d53c60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D52F00
		Ram Offset 0x182d54100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 