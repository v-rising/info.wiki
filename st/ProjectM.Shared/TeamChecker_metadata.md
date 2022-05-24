Type: ProjectM.TeamChecker:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.ITeamChecker

	Field: _IsClientWorld
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _GetUnitTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitTeam>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _GetNeutralTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.NeutralTeam>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GetClanTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _GetUserTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GetTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _GetFaction
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Faction>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _GetTeamAllies
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _TeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.TeamChecker
		File Offset 0x01C79480
		Ram Offset 0x181c7a080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 2:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.TeamChecker
		File Offset 0x01C79210
		Ram Offset 0x181c79e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: CreateWithoutCache:
		Accessibility: Public
		Return Type: ProjectM.TeamChecker
		File Offset 0x01C78FA0
		Ram Offset 0x181c79ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: SetCheckedTeamCache:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A3E0
		Ram Offset 0x181c7afe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cache
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79E90
		Ram Offset 0x181c7aa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selfEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79DF0
		Ram Offset 0x181c7a9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: targetTeam
			Type: ProjectM.Team
			Default Value: 
	Method: IsEnemies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79EF0
		Ram Offset 0x181c7aaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsEnemies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79F50
		Ram Offset 0x181c7ab50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Team
			Default Value: 
	Method: IsNeutral:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7A060
		Ram Offset 0x181c7ac60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsUnit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7A0D0
		Ram Offset 0x181c7acd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsInClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79FF0
		Ram Offset 0x181c7abf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetClanEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7A3F0
		Ram Offset 0x181c7aff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: clanEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C79740
		Ram Offset 0x181c7a340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C796F0
		Ram Offset 0x181c7a2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C797B0
		Ram Offset 0x181c7a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C79830
		Ram Offset 0x181c7a430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78D50
		Ram Offset 0x181c79950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: LeaveClan:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A140
		Ram Offset 0x181c7ad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clanEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78CB0
		Ram Offset 0x181c798b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78E10
		Ram Offset 0x181c79a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78F20
		Ram Offset 0x181c79b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78EB0
		Ram Offset 0x181c79ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A330
		Ram Offset 0x181c7af30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A2A0
		Ram Offset 0x181c7aea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A1A0
		Ram Offset 0x181c7ada0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7A230
		Ram Offset 0x181c7ae30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamA
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamB
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUnitTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79D50
		Ram Offset 0x181c7a950
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasNeutralTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79C60
		Ram Offset 0x181c7a860
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasClanTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79BC0
		Ram Offset 0x181c7a7c0
		Virtual Method Slot: 8

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUserTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79DA0
		Ram Offset 0x181c7a9a0
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79D00
		Ram Offset 0x181c7a900
		Virtual Method Slot: 10

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasFaction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79C10
		Ram Offset 0x181c7a810
		Virtual Method Slot: 11

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeamAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C79CB0
		Ram Offset 0x181c7a8b0
		Virtual Method Slot: 12

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUnitTeam:
		Accessibility: Public
		Return Type: ProjectM.UnitTeam
		File Offset 0x01C79B00
		Ram Offset 0x181c7a700
		Virtual Method Slot: 13

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetNeutralTeam:
		Accessibility: Public
		Return Type: ProjectM.NeutralTeam
		File Offset 0x01C799B0
		Ram Offset 0x181c7a5b0
		Virtual Method Slot: 14

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetClanTeam:
		Accessibility: Public
		Return Type: ProjectM.ClanTeam
		File Offset 0x01C798A0
		Ram Offset 0x181c7a4a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUserTeam:
		Accessibility: Public
		Return Type: ProjectM.UserTeam
		File Offset 0x01C79B50
		Ram Offset 0x181c7a750
		Virtual Method Slot: 16

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeam:
		Accessibility: Public
		Return Type: ProjectM.Team
		File Offset 0x01C79A70
		Ram Offset 0x181c7a670
		Virtual Method Slot: 17

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetFaction:
		Accessibility: Public
		Return Type: ProjectM.Faction
		File Offset 0x01C79960
		Ram Offset 0x181c7a560
		Virtual Method Slot: 18

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeamAllies:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies>
		File Offset 0x01C79A00
		Ram Offset 0x181c7a600
		Virtual Method Slot: 19

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsClientWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00704650
		Ram Offset 0x180705250
		Virtual Method Slot: 4

	Method: GetTeamsChecked:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x01C79AF0
		Ram Offset 0x181c7a6f0
		Virtual Method Slot: 5
