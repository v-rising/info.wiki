Type: ProjectM.TeamCheckerFunctions`1:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F283E0
		Ram Offset 0x184f28fe0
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
		File Offset 0x04F281E0
		Ram Offset 0x184f28de0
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
		File Offset 0x04F27F50
		Ram Offset 0x184f28b50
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
		File Offset 0x04F28640
		Ram Offset 0x184f29240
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
		File Offset 0x04F286F0
		Ram Offset 0x184f292f0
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
		File Offset 0x04E1A230
		Ram Offset 0x184e1ae30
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
		File Offset 0x04F28BC0
		Ram Offset 0x184f297c0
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
		File Offset 0x04F278F0
		Ram Offset 0x184f284f0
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
		File Offset 0x04F27A20
		Ram Offset 0x184f28620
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
		File Offset 0x04E19850
		Ram Offset 0x184e1a450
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
		File Offset 0x04F27E60
		Ram Offset 0x184f28a60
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
		File Offset 0x04F27B40
		Ram Offset 0x184f28740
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
		File Offset 0x04E18BD0
		Ram Offset 0x184e197d0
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
		File Offset 0x04F287A0
		Ram Offset 0x184f293a0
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
		File Offset 0x04E18E60
		Ram Offset 0x184e19a60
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
		File Offset 0x04E18F80
		Ram Offset 0x184e19b80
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
		File Offset 0x04F276A0
		Ram Offset 0x184f282a0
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
		File Offset 0x04F277A0
		Ram Offset 0x184f283a0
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
		File Offset 0x04E1A6F0
		Ram Offset 0x184e1b2f0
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
		File Offset 0x04E1A5D0
		Ram Offset 0x184e1b1d0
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
		File Offset 0x04E1A880
		Ram Offset 0x184e1b480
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
		File Offset 0x04F28930
		Ram Offset 0x184f29530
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
		File Offset 0x04E19960
		Ram Offset 0x184e1a560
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
		File Offset 0x04E1AE50
		Ram Offset 0x184e1ba50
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
		File Offset 0x04E1AE20
		Ram Offset 0x184e1ba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: T
			Default Value: 
		Parameter 1:
			Name: networkedEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 