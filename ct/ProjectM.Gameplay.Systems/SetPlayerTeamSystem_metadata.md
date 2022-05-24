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
		File Offset 0x0249F420
		Ram Offset 0x1824a0620
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0249F510
		Ram Offset 0x1824a0710
		Virtual Method Slot: 13

	Method: SetNewTeam:
		Accessibility: Private
		Return Type: ProjectM.Team
		File Offset 0x0249F6A0
		Ram Offset 0x1824a08a0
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
		File Offset 0x0249F1B0
		Ram Offset 0x1824a03b0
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
		File Offset 0x0249F9B0
		Ram Offset 0x1824a0bb0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0249F250
		Ram Offset 0x1824a0450
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetPlayerTeamJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249FBA0
		Ram Offset 0x1824a0da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 