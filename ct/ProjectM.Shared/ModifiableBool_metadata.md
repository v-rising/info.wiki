Type: ProjectM.ModifiableBool:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.ModifiableBool>
		ProjectM.IModifiable`2<System.Boolean,ProjectM.BoolModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<System.Boolean>
		ProjectM.IRemovableModifiable

	Field: _BaseValue
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x2
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02596540
		Ram Offset 0x182597740
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02596570
		Ram Offset 0x182597770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025966D0
		Ram Offset 0x1825978d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiableBool
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E13FD0
		Ram Offset 0x180e151d0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableBool
		File Offset 0x02595FF0
		Ram Offset 0x1825971f0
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
			Type: System.Boolean
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiableBool
		File Offset 0x025960A0
		Ram Offset 0x1825972a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00E13FD0
		Ram Offset 0x180e151d0
		Virtual Method Slot: 5

	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02596550
		Ram Offset 0x182597750
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02596540
		Ram Offset 0x182597740
		Virtual Method Slot: 7

	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02596570
		Ram Offset 0x182597770
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x025960C0
		Ram Offset 0x1825972c0
		Virtual Method Slot: 9

	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02596560
		Ram Offset 0x182597760
		Virtual Method Slot: 10

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02596350
		Ram Offset 0x182597550
		Virtual Method Slot: 11

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02595E60
		Ram Offset 0x182597060
		Virtual Method Slot: 12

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
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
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
		File Offset 0x02595F30
		Ram Offset 0x182597130
		Virtual Method Slot: 17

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
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02595DA0
		Ram Offset 0x182596fa0
		Virtual Method Slot: 19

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
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025961F0
		Ram Offset 0x1825973f0
		Virtual Method Slot: 18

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
			Type: System.Boolean
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025962A0
		Ram Offset 0x1825974a0
		Virtual Method Slot: 20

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
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02596660
		Ram Offset 0x182597860
		Virtual Method Slot: 13

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02596170
		Ram Offset 0x182597370
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025965F0
		Ram Offset 0x1825977f0
		Virtual Method Slot: 15

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02596580
		Ram Offset 0x182597780
		Virtual Method Slot: 22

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
		File Offset 0x025960C0
		Ram Offset 0x1825972c0
		Virtual Method Slot: 21

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>
		File Offset 0x025960D0
		Ram Offset 0x1825972d0
		Virtual Method Slot: 16

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02596090
		Ram Offset 0x182597290
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableBool
			Default Value: 