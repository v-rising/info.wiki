Type: ProjectM.ModifiableEntity:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.IModifiable`2<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<Unity.Entities.Entity>
		ProjectM.IRemovableModifiable
		System.IEquatable`1<ProjectM.ModifiableEntity>

	Field: _BaseValue
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableEntity
		File Offset 0x00DBCFA0
		Ram Offset 0x180dbdba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiableEntity
		File Offset 0x00DBD0E0
		Ram Offset 0x180dbdce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 6

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x00DBD110
		Ram Offset 0x180dbdd10
		Virtual Method Slot: 8

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBD590
		Ram Offset 0x180dbe190
		Virtual Method Slot: 9

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBD3A0
		Ram Offset 0x180dbdfa0
		Virtual Method Slot: 10

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DBCE10
		Ram Offset 0x180dbda10
		Virtual Method Slot: 11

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
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
		Parameter 5:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DBCD50
		Ram Offset 0x180dbd950
		Virtual Method Slot: 16

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: other
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 4:
			Name: modValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD2F0
		Ram Offset 0x180dbdef0
		Virtual Method Slot: 17

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 3:
			Name: modValue
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DBCEE0
		Ram Offset 0x180dbdae0
		Virtual Method Slot: 18

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 1:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: other
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 4:
			Name: modValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD240
		Ram Offset 0x180dbde40
		Virtual Method Slot: 19

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 3:
			Name: modValue
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD690
		Ram Offset 0x180dbe290
		Virtual Method Slot: 12

		Parameter 0:
			Name: newValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD1C0
		Ram Offset 0x180dbddc0
		Virtual Method Slot: 13

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD5B0
		Ram Offset 0x180dbe1b0
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD620
		Ram Offset 0x180dbe220
		Virtual Method Slot: 21

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
	Method: GetModifiableId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBD110
		Ram Offset 0x180dbdd10
		Virtual Method Slot: 20

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
		File Offset 0x00DBD120
		Ram Offset 0x180dbdd20
		Virtual Method Slot: 15

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiableEntity
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD700
		Ram Offset 0x180dbe300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.ModifiableEntity
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.ModifiableEntity
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD730
		Ram Offset 0x180dbe330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.ModifiableEntity
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.ModifiableEntity
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD080
		Ram Offset 0x180dbdc80
		Virtual Method Slot: 0

		Parameter 0:
			Name: o
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBAF20
		Ram Offset 0x180dbbb20
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBD060
		Ram Offset 0x180dbdc60
		Virtual Method Slot: 22

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableEntity
			Default Value: 