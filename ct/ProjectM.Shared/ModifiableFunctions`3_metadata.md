Type: ProjectM.ModifiableFunctions`3:
	Base Class: 
		System.Object

	Interfaces:

	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x037B7F30
		Ram Offset 0x1837b9130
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
		File Offset 0x037B8EF0
		Ram Offset 0x1837ba0f0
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
		File Offset 0x037B6E90
		Ram Offset 0x1837b8090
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
		File Offset 0x037B71B0
		Ram Offset 0x1837b83b0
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
		File Offset 0x037B9EB0
		Ram Offset 0x1837bb0b0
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
		File Offset 0x037B9550
		Ram Offset 0x1837ba750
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
		File Offset 0x037B9490
		Ram Offset 0x1837ba690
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
		File Offset 0x037BB240
		Ram Offset 0x1837bc440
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
		File Offset 0x037BC180
		Ram Offset 0x1837bd380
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
		File Offset 0x037BB500
		Ram Offset 0x1837bc700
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
		File Offset 0x037BB450
		Ram Offset 0x1837bc650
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
		File Offset 0x037BB5B0
		Ram Offset 0x1837bc7b0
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
		File Offset 0x037BD110
		Ram Offset 0x1837be310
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