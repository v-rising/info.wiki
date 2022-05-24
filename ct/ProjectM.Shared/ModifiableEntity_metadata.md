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
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableEntity
		File Offset 0x02596930
		Ram Offset 0x182597b30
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
		File Offset 0x02596A70
		Ram Offset 0x182597c70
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
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 6

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x01305820
		Ram Offset 0x181306a20
		Virtual Method Slot: 8

	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01305830
		Ram Offset 0x181306a30
		Virtual Method Slot: 9

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02596D20
		Ram Offset 0x182597f20
		Virtual Method Slot: 10

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x025967A0
		Ram Offset 0x1825979a0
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
		File Offset 0x025966E0
		Ram Offset 0x1825978e0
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
		File Offset 0x02596C70
		Ram Offset 0x182597e70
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
		File Offset 0x02596870
		Ram Offset 0x182597a70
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
		File Offset 0x02596BC0
		Ram Offset 0x182597dc0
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
		File Offset 0x02596FF0
		Ram Offset 0x1825981f0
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
		File Offset 0x02596B40
		Ram Offset 0x182597d40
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
		File Offset 0x02596F10
		Ram Offset 0x182598110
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
		File Offset 0x02596F80
		Ram Offset 0x182598180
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
		File Offset 0x01305820
		Ram Offset 0x181306a20
		Virtual Method Slot: 20

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>
		File Offset 0x02596AA0
		Ram Offset 0x182597ca0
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
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiableEntity
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02597060
		Ram Offset 0x182598260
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
		File Offset 0x02597090
		Ram Offset 0x182598290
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
		File Offset 0x02596A10
		Ram Offset 0x182597c10
		Virtual Method Slot: 0

		Parameter 0:
			Name: o
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CEA270
		Ram Offset 0x180ceb470
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025969F0
		Ram Offset 0x182597bf0
		Virtual Method Slot: 22

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableEntity
			Default Value: 