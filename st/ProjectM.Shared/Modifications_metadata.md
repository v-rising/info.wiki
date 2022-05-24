Type: ProjectM.Modifications:
	Base Class: 
		System.Object

	Interfaces:

	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x0125C750
		Ram Offset 0x18125d350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationIDs
			Type: ProjectM.ModificationIDs
			Default Value: 
		Parameter 1:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 2:
			Name: modValue
			Type: TModValue
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifiableIdentifier
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TMod>
			Default Value: 
		Parameter 6:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025010B0
		Ram Offset 0x182501cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: TModValue
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TMod>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02501750
		Ram Offset 0x182502350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TMod>
			Default Value: 