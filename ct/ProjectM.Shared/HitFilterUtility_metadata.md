Type: ProjectM.Scripting.HitFilterUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Check:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033C5130
		Ram Offset 0x1833c6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
		Parameter 2:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 4:
			Name: getHealth
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
			Default Value: 
		Parameter 5:
			Name: getDead
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
			Default Value: 
	Method: Check:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033C4EA0
		Ram Offset 0x1833c60a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 2:
			Name: contextEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
	Method: CheckHealth:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C4A20
		Ram Offset 0x1833c5c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getHealth
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
			Default Value: 
		Parameter 1:
			Name: getDead
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
			Default Value: 
		Parameter 2:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 3:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CheckHealth:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C4AE0
		Ram Offset 0x1833c5ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 2:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CheckImmaterial:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C4BA0
		Ram Offset 0x1833c5da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 2:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CheckTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C4C30
		Ram Offset 0x1833c5e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
		Parameter 1:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 2:
			Name: contextEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CheckTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C4D60
		Ram Offset 0x1833c5f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 2:
			Name: hitFilter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
		Parameter 3:
			Name: contextEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: entityHit
			Type: Unity.Entities.Entity
			Default Value: 