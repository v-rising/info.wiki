Type: ProjectM.SetPlayerTeamSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SetPlayerTeamSystem/<>c__DisplayClass3_0
		ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>SetPlayerTeamJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>SetPlayerTeamJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D17A60
		Ram Offset 0x180d18660
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D17B50
		Ram Offset 0x180d18750
		Virtual Method Slot: 13

	Method: SetNewTeam:
		Accessibility: Private
		Return Type: ProjectM.Team
		File Offset 0x00D17CE0
		Ram Offset 0x180d188e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: newTeamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateNewTeam:
		Accessibility: Private
		Return Type: ProjectM.Team
		File Offset 0x00D177F0
		Ram Offset 0x180d183f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: playerTeamPrefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00D17FF0
		Ram Offset 0x180d18bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00D17890
		Ram Offset 0x180d18490
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetPlayerTeamJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D181E0
		Ram Offset 0x180d18de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 