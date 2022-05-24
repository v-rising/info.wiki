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
		File Offset 0x01C77EC0
		Ram Offset 0x181c78ac0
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
		File Offset 0x01C77F40
		Ram Offset 0x181c78b40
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
		File Offset 0x01C77E50
		Ram Offset 0x181c78a50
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
		File Offset 0x01C78640
		Ram Offset 0x181c79240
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
		File Offset 0x01C786A0
		Ram Offset 0x181c792a0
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
		File Offset 0x01C787E0
		Ram Offset 0x181c793e0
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
		File Offset 0x01C78740
		Ram Offset 0x181c79340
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
		File Offset 0x01C788B0
		Ram Offset 0x181c794b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsUnit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78920
		Ram Offset 0x181c79520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsInClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78840
		Ram Offset 0x181c79440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetClanEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78C30
		Ram Offset 0x181c79830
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
		File Offset 0x01C77FC0
		Ram Offset 0x181c78bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C78030
		Ram Offset 0x181c78c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C78080
		Ram Offset 0x181c78c80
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
		File Offset 0x01C77D10
		Ram Offset 0x181c78910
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
		File Offset 0x01C78990
		Ram Offset 0x181c79590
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
		File Offset 0x01C77B60
		Ram Offset 0x181c78760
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
		File Offset 0x01C77C00
		Ram Offset 0x181c78800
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
		File Offset 0x01C77DD0
		Ram Offset 0x181c789d0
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
		File Offset 0x01C77CA0
		Ram Offset 0x181c788a0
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
		File Offset 0x01C78B80
		Ram Offset 0x181c79780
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
		File Offset 0x01C789F0
		Ram Offset 0x181c795f0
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
		File Offset 0x01C78AF0
		Ram Offset 0x181c796f0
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
		File Offset 0x01C78A80
		Ram Offset 0x181c79680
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
		File Offset 0x01C785A0
		Ram Offset 0x181c791a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasNeutralTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C784B0
		Ram Offset 0x181c790b0
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasClanTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78410
		Ram Offset 0x181c79010
		Virtual Method Slot: 8

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUserTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C785F0
		Ram Offset 0x181c791f0
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78550
		Ram Offset 0x181c79150
		Virtual Method Slot: 10

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasFaction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78460
		Ram Offset 0x181c79060
		Virtual Method Slot: 11

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasTeamAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C78500
		Ram Offset 0x181c79100
		Virtual Method Slot: 12

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUnitTeam:
		Accessibility: Public
		Return Type: ProjectM.UnitTeam
		File Offset 0x01C78350
		Ram Offset 0x181c78f50
		Virtual Method Slot: 13

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetNeutralTeam:
		Accessibility: Public
		Return Type: ProjectM.NeutralTeam
		File Offset 0x01C78210
		Ram Offset 0x181c78e10
		Virtual Method Slot: 14

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetClanTeam:
		Accessibility: Public
		Return Type: ProjectM.ClanTeam
		File Offset 0x01C78100
		Ram Offset 0x181c78d00
		Virtual Method Slot: 15

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetUserTeam:
		Accessibility: Public
		Return Type: ProjectM.UserTeam
		File Offset 0x01C783A0
		Ram Offset 0x181c78fa0
		Virtual Method Slot: 16

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeam:
		Accessibility: Public
		Return Type: ProjectM.Team
		File Offset 0x01C782D0
		Ram Offset 0x181c78ed0
		Virtual Method Slot: 17

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetFaction:
		Accessibility: Public
		Return Type: ProjectM.Faction
		File Offset 0x01C781C0
		Ram Offset 0x181c78dc0
		Virtual Method Slot: 18

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTeamAllies:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies>
		File Offset 0x01C78260
		Ram Offset 0x181c78e60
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
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 5
