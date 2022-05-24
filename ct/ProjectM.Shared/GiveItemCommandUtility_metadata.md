Type: ProjectM.GiveItemCommandUtility:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: GuidPrefix
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value:  - Guid: 

	Method: GenerateGiveItemParameterString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x033C2660
		Ram Offset 0x1833c3860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: surroundWithCitationMarks
			Type: System.Boolean
			Default Value: 
	Method: RunGiveItemCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C2700
		Ram Offset 0x1833c3900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: amount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: showInConsole
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: optionalName
			Type: System.String
			Default Value: 