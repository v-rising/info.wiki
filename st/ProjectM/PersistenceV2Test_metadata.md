Type: ProjectM.PersistenceV2Test:
	Base Class: 
		System.Object

	Interfaces:

	Method: CreateLoadTestWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x04A41960
		Ram Offset 0x184a42560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
		Parameter 1:
			Name: forceUseSubScenes
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: keepLoadedDataAfterLoad
			Type: System.Boolean
			Default Value: 
	Method: TriggerNewLoad:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A41FF0
		Ram Offset 0x184a42bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: saveToLoad
			Type: System.String
			Default Value: 
	Method: DestroyLoadTest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A41FB0
		Ram Offset 0x184a42bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 