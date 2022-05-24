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
		File Offset 0x037026A0
		Ram Offset 0x1837038a0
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
		File Offset 0x03702430
		Ram Offset 0x183703630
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
		File Offset 0x037021C0
		Ram Offset 0x1837033c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: SetCheckedTeamCache:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029DF940
		Ram Offset 0x1829e0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cache
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037030A0
		Ram Offset 0x1837042a0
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
		File Offset 0x03703000
		Ram Offset 0x183704200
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
		File Offset 0x03703100
		Ram Offset 0x183704300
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
		File Offset 0x03703160
		Ram Offset 0x183704360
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
		File Offset 0x03703270
		Ram Offset 0x183704470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsUnit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037032E0
		Ram Offset 0x1837044e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsInClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03703200
		Ram Offset 0x183704400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetClanEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037035F0
		Ram Offset 0x1837047f0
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
		File Offset 0x03702960
		Ram Offset 0x183703b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03702910
		Ram Offset 0x183703b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037029D0
		Ram Offset 0x183703bd0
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
		File Offset 0x03702A50
		Ram Offset 0x183703c50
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
		File Offset 0x03701F70
		Ram Offset 0x183703170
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
		File Offset 0x03703350
		Ram Offset 0x183704550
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
		File Offset 0x03701ED0
		Ram Offset 0x1837030d0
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
		File Offset 0x03702030
		Ram Offset 0x183703230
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
		File Offset 0x03702140
		Ram Offset 0x183703340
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
		File Offset 0x037020D0
		Ram Offset 0x1837032d0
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
		File Offset 0x03703540
		Ram Offset 0x183704740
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
		File Offset 0x037034B0
		Ram Offset 0x1837046b0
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
		File Offset 0x037033B0
		Ram Offset 0x1837045b0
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
		File Offset 0x03703440
		Ram Offset 0x183704640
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
		File Offset 0x03702F60
		Ram Offset 0x183704160
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasNeutralTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702E70
		Ram Offset 0x183704070
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasClanTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702DD0
		Ram Offset 0x183703fd0
		Virtual Method Slot: 8

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUserTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702FB0
		Ram Offset 0x1837041b0
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702F10
		Ram Offset 0x183704110
		Virtual Method Slot: 10

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasFaction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702E20
		Ram Offset 0x183704020
		Virtual Method Slot: 11

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeamAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03702EC0
		Ram Offset 0x1837040c0
		Virtual Method Slot: 12

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUnitTeam:
		Accessibility: Public
		Return Type: ProjectM.UnitTeam
		File Offset 0x03702D10
		Ram Offset 0x183703f10
		Virtual Method Slot: 13

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetNeutralTeam:
		Accessibility: Public
		Return Type: ProjectM.NeutralTeam
		File Offset 0x03702BD0
		Ram Offset 0x183703dd0
		Virtual Method Slot: 14

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetClanTeam:
		Accessibility: Public
		Return Type: ProjectM.ClanTeam
		File Offset 0x03702AC0
		Ram Offset 0x183703cc0
		Virtual Method Slot: 15

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUserTeam:
		Accessibility: Public
		Return Type: ProjectM.UserTeam
		File Offset 0x03702D60
		Ram Offset 0x183703f60
		Virtual Method Slot: 16

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeam:
		Accessibility: Public
		Return Type: ProjectM.Team
		File Offset 0x03702C90
		Ram Offset 0x183703e90
		Virtual Method Slot: 17

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetFaction:
		Accessibility: Public
		Return Type: ProjectM.Faction
		File Offset 0x03702B80
		Ram Offset 0x183703d80
		Virtual Method Slot: 18

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeamAllies:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies>
		File Offset 0x03702C20
		Ram Offset 0x183703e20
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
		File Offset 0x029DF880
		Ram Offset 0x1829e0a80
		Virtual Method Slot: 5
