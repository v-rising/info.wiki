Type: ProjectM.TeamCheckerMain:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.ITeamChecker

	Field: _IsClientWorld
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _TeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x037010E0
		Ram Offset 0x1837022e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x03701160
		Ram Offset 0x183702360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x03701070
		Ram Offset 0x183702270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701860
		Ram Offset 0x183702a60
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
		File Offset 0x037018C0
		Ram Offset 0x183702ac0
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
		File Offset 0x03701A00
		Ram Offset 0x183702c00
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
		File Offset 0x03701960
		Ram Offset 0x183702b60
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
		File Offset 0x03701AD0
		Ram Offset 0x183702cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsUnit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701B40
		Ram Offset 0x183702d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsInClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701A60
		Ram Offset 0x183702c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetClanEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701E50
		Ram Offset 0x183703050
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
		File Offset 0x037011E0
		Ram Offset 0x1837023e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03701250
		Ram Offset 0x183702450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037012A0
		Ram Offset 0x1837024a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03700F30
		Ram Offset 0x183702130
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
		File Offset 0x03701BB0
		Ram Offset 0x183702db0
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
		File Offset 0x03700D80
		Ram Offset 0x183701f80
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
		File Offset 0x03700E20
		Ram Offset 0x183702020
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
		File Offset 0x03700FF0
		Ram Offset 0x1837021f0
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
		File Offset 0x03700EC0
		Ram Offset 0x1837020c0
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
		File Offset 0x03701DA0
		Ram Offset 0x183702fa0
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
		File Offset 0x03701C10
		Ram Offset 0x183702e10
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
		File Offset 0x03701D10
		Ram Offset 0x183702f10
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
		File Offset 0x03701CA0
		Ram Offset 0x183702ea0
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
		File Offset 0x037017C0
		Ram Offset 0x1837029c0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasNeutralTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037016D0
		Ram Offset 0x1837028d0
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasClanTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701630
		Ram Offset 0x183702830
		Virtual Method Slot: 8

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUserTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701810
		Ram Offset 0x183702a10
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701770
		Ram Offset 0x183702970
		Virtual Method Slot: 10

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasFaction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701680
		Ram Offset 0x183702880
		Virtual Method Slot: 11

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeamAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03701720
		Ram Offset 0x183702920
		Virtual Method Slot: 12

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUnitTeam:
		Accessibility: Public
		Return Type: ProjectM.UnitTeam
		File Offset 0x03701570
		Ram Offset 0x183702770
		Virtual Method Slot: 13

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetNeutralTeam:
		Accessibility: Public
		Return Type: ProjectM.NeutralTeam
		File Offset 0x03701430
		Ram Offset 0x183702630
		Virtual Method Slot: 14

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetClanTeam:
		Accessibility: Public
		Return Type: ProjectM.ClanTeam
		File Offset 0x03701320
		Ram Offset 0x183702520
		Virtual Method Slot: 15

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUserTeam:
		Accessibility: Public
		Return Type: ProjectM.UserTeam
		File Offset 0x037015C0
		Ram Offset 0x1837027c0
		Virtual Method Slot: 16

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeam:
		Accessibility: Public
		Return Type: ProjectM.Team
		File Offset 0x037014F0
		Ram Offset 0x1837026f0
		Virtual Method Slot: 17

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetFaction:
		Accessibility: Public
		Return Type: ProjectM.Faction
		File Offset 0x037013E0
		Ram Offset 0x1837025e0
		Virtual Method Slot: 18

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeamAllies:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies>
		File Offset 0x03701480
		Ram Offset 0x183702680
		Virtual Method Slot: 19

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsClientWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E13FD0
		Ram Offset 0x180e151d0
		Virtual Method Slot: 4

	Method: GetTeamsChecked:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 5
