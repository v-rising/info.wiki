Type: ProjectM.CompatibilityCLI:
	Base Class: 
		System.Object

	Interfaces:

	Method: CheckIfCheckCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247A9E0
		Ram Offset 0x18247bbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exitApplication
			Type: System.Boolean
			Default Value: 
	Method: CheckVersionCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247B0F0
		Ram Offset 0x18247c2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetValidationPath
			Type: System.String
			Default Value: 
	Method: CheckVersionCompatibility:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0247AD80
		Ram Offset 0x18247bf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localValidation
			Type: ProjectM.Compatibility.PersistenceCompatibilityData
			Default Value: 
		Parameter 1:
			Name: targetValidation
			Type: ProjectM.Compatibility.PersistenceCompatibilityData
			Default Value: 
		Parameter 2:
			Name: resultStr
			Type: System.String
			Default Value: 
	Method: CheckIfGenerateCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247AB40
		Ram Offset 0x18247bd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exitApplication
			Type: System.Boolean
			Default Value: 
	Method: GenerateVersionCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247B9F0
		Ram Offset 0x18247cbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outputFolderPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: applicationType
			Type: ProjectM.ApplicationType
			Default Value: 
		Parameter 2:
			Name: conversionMethod
			Type: ProjectM.PrefabConversionMethod
			Default Value: 
	Method: CreateServerWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x0247B360
		Ram Offset 0x18247c560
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