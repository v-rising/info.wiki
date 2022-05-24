Type: ProjectM.Behaviours.AIDebugUtility:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: DefaultSnapshotCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1800

	Method: SetDebugTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02688260
		Ram Offset 0x182689460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: scrubSnapshotCount
			Type: System.Int32
			Default Value: 1800
	Method: RemoveDebugTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026881B0
		Ram Offset 0x1826893b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: RemoveAllComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02750EB0
		Ram Offset 0x1827520b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 