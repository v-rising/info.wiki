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
		File Offset 0x00E9E9E0
		Ram Offset 0x180e9f5e0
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
		File Offset 0x00E9E930
		Ram Offset 0x180e9f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: RemoveAllComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A96690
		Ram Offset 0x184a97290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 