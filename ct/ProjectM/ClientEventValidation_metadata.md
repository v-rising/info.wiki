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
		File Offset 0x023EEFA0
		Ram Offset 0x1823f01a0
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
		File Offset 0x023EF0D0
		Ram Offset 0x1823f02d0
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
		File Offset 0x023EF410
		Ram Offset 0x1823f0610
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