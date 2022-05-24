Type: ProjectM.ClientEventValidation:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: MAX_INTERACT_DISTANCE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Static Field: MAX_INTERACT_DISTANCE_SQ
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 400

	Method: CouldReasonablyInteractWith:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049BE910
		Ram Offset 0x1849bf510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: interacted
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
	Method: IsInteractingWithInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049BEA40
		Ram Offset 0x1849bf640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: IsInteractingWithWorkstation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049BED80
		Ram Offset 0x1849bf980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: workstation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 