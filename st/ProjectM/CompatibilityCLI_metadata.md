Type: ProjectM.CompatibilityCLI:
	Base Class: 
		System.Object

	Interfaces:

	Method: CheckIfCheckCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A18C80
		Ram Offset 0x184a19880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exitApplication
			Type: System.Boolean
			Default Value: 
	Method: CheckVersionCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A19390
		Ram Offset 0x184a19f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetValidationPath
			Type: System.String
			Default Value: 
	Method: CheckVersionCompatibility:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A19020
		Ram Offset 0x184a19c20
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
		File Offset 0x04A18DE0
		Ram Offset 0x184a199e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exitApplication
			Type: System.Boolean
			Default Value: 
	Method: GenerateVersionCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A19C90
		Ram Offset 0x184a1a890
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
		File Offset 0x04A19600
		Ram Offset 0x184a1a200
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