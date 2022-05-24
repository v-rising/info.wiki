Type: ProjectM.TeamCheckerFunctions`1:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04473090
		Ram Offset 0x184474290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: selfEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04472C90
		Ram Offset 0x184473e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: targetTeam
			Type: ProjectM.Team
			Default Value: 
	Method: IsAllies_Recursive:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04472510
		Ram Offset 0x184473710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: teamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: team
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: targetTeam
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsNeutral:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x044733A0
		Ram Offset 0x1844745a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsUnit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04473500
		Ram Offset 0x184474700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: IsInClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x044732F0
		Ram Offset 0x1844744f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetClanEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04474270
		Ram Offset 0x184475470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: clanEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04471560
		Ram Offset 0x184472760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: GetAlliedUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x044717C0
		Ram Offset 0x1844729c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472220
		Ram Offset 0x184473420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetAlliedUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472040
		Ram Offset 0x184473240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetAlliedUsers_Recursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04471D20
		Ram Offset 0x184472f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: teamEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: output
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: teamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04470CF0
		Ram Offset 0x184471ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 3:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: LeaveClan:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473660
		Ram Offset 0x184474860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: clanEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04470F80
		Ram Offset 0x184472180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 3:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044712F0
		Ram Offset 0x1844724f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044710A0
		Ram Offset 0x1844722a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044711A0
		Ram Offset 0x1844723a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473C10
		Ram Offset 0x184474e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 3:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473EC0
		Ram Offset 0x1844750c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: teamA
			Type: ProjectM.Team
			Default Value: 
		Parameter 3:
			Name: teamBEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473DA0
		Ram Offset 0x184474fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: teamAEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamB
			Type: ProjectM.Team
			Default Value: 
	Method: RemoveAllies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473980
		Ram Offset 0x184474b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: teamA
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamB
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUnitRelation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04472330
		Ram Offset 0x184473530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: relation
			Type: ProjectM.UnitRelation
			Default Value: 
		Parameter 2:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
		Parameter 3:
			Name: otherFaction
			Type: ProjectM.Faction
			Default Value: 
		Parameter 4:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 5:
			Name: otherTeam
			Type: ProjectM.Team
			Default Value: 
	Method: _GetTeamEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04474680
		Ram Offset 0x184475880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: _GetEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04474650
		Ram Offset 0x184475850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: networkedEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 