Type: ProjectM.Scripting.HitFilterUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Check:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0189E850
		Ram Offset 0x18189f450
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
		File Offset 0x0189E5C0
		Ram Offset 0x18189f1c0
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
		File Offset 0x0189E140
		Ram Offset 0x18189ed40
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
		File Offset 0x0189E200
		Ram Offset 0x18189ee00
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
		File Offset 0x0189E2C0
		Ram Offset 0x18189eec0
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
		File Offset 0x0189E350
		Ram Offset 0x18189ef50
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
		File Offset 0x0189E480
		Ram Offset 0x18189f080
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