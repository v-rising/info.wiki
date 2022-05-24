Type: ProjectM.ModifiableFunctions`3:
	Base Class: 
		System.Object

	Interfaces:

	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x04D59680
		Ram Offset 0x184d5a280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: modificationStructure
			Type: ProjectM.ModificationStructure
			Default Value: 
		Parameter 2:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 3:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 4:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
		Parameter 6:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x04D5A640
		Ram Offset 0x184d5b240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: modStructure
			Type: ProjectM.ModificationStructure
			Default Value: 
		Parameter 3:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 6:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 7:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x04D585E0
		Ram Offset 0x184d591e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 2:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 5:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 6:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x04D58900
		Ram Offset 0x184d59500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 2:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 5:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 6:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5B600
		Ram Offset 0x184d5c200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 2:
			Name: modValue
			Type: TValue
			Default Value: 
		Parameter 3:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
		Parameter 4:
			Name: log
			Type: System.Boolean
			Default Value: True
	Method: ModifyModification:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04D5ACA0
		Ram Offset 0x184d5b8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 4:
			Name: modValue
			Type: TValue
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5ABE0
		Ram Offset 0x184d5b7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 4:
			Name: modValue
			Type: TValue
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5C990
		Ram Offset 0x184d5d590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 4:
			Name: modValue
			Type: TValue
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5D8D0
		Ram Offset 0x184d5e4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5CC50
		Ram Offset 0x184d5d850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5CBA0
		Ram Offset 0x184d5d7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D5CD00
		Ram Offset 0x184d5d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 
		Parameter 3:
			Name: log
			Type: System.Boolean
			Default Value: True
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D5E860
		Ram Offset 0x184d5f460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modification
			Type: TModifiable
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: TValue
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<TModification>
			Default Value: 