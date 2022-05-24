Type: ProjectM.SpawnChainUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetRemainingDuration:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x022B9B40
		Ram Offset 0x1822bad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instanceData
			Type: ProjectM.AutoChainInstanceData
			Default Value: 
		Parameter 1:
			Name: serverElapsedSeconds
			Type: System.Double
			Default Value: 
	Method: GetTimePassed:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x022B9B50
		Ram Offset 0x1822bad50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instanceData
			Type: ProjectM.AutoChainInstanceData
			Default Value: 
		Parameter 1:
			Name: constants
			Type: ProjectM.AutoChainTransitionConstants
			Default Value: 
		Parameter 2:
			Name: serverElapsedSeconds
			Type: System.Double
			Default Value: 
	Method: CreateAutoChainData:
		Accessibility: Public
		Return Type: ProjectM.AutoChainInstanceData
		File Offset 0x022B9A90
		Ram Offset 0x1822bac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: usesAutoChain
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: autoChainConstants
			Type: ProjectM.AutoChainTransitionConstants
			Default Value: 
		Parameter 2:
			Name: serverElapsedSeconds
			Type: System.Double
			Default Value: 
		Parameter 3:
			Name: durationToPassForward
			Type: System.Double
			Default Value: 
	Method: TryCalculateDurationUntilMainElement:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B9B80
		Ram Offset 0x1822bad80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromElementIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: chainConstants
			Type: ProjectM.SpawnChainData/SpawnChainConstants
			Default Value: 
		Parameter 2:
			Name: autoTransitionDurationToMainElement
			Type: System.Double
			Default Value: 
	Method: GetRandomInitialSpawnChainElementElapsed:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x022B9AE0
		Ram Offset 0x1822bace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 1:
			Name: spawnChainElement
			Type: ProjectM.SpawnChainBlobAsset/ChainElement
			Default Value: 