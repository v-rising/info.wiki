Type: ProjectM.IModifiable`2:
	Base Class: 
		

	Interfaces:
		ProjectM.IModifiableBaseMethods`1<TValue>
		ProjectM.IRemovableModifiable

	Method: get_BaseValue:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: set_BaseValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: UpdateCalculatedValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: modificationStructure
			Type: ProjectM.ModificationStructure
			Default Value: 
		Parameter 1:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 2:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
		Parameter 5:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

		Parameter 0:
			Name: newValue
			Type: TValue
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<TModification>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 