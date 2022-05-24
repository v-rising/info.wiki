Type: ProjectM.ModifiableFloat:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.ModifiableFloat>
		ProjectM.IModifiable`2<System.Single,ProjectM.FloatModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<System.Single>
		ProjectM.IRemovableModifiable

	Field: _BaseValue
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01BCBB50
		Ram Offset 0x181bccd50
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CA520
		Ram Offset 0x1813cb720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011625E0
		Ram Offset 0x1811637e0
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01BCBB50
		Ram Offset 0x181bccd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiableFloat
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableFloat
		File Offset 0x025980E0
		Ram Offset 0x1825992e0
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
			Type: System.Single
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiableFloat
		File Offset 0x025981C0
		Ram Offset 0x1825993c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x011625E0
		Ram Offset 0x1811637e0
		Virtual Method Slot: 5

	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013CA530
		Ram Offset 0x1813cb730
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01BCBB50
		Ram Offset 0x181bccd50
		Virtual Method Slot: 7

	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013CA520
		Ram Offset 0x1813cb720
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x025981E0
		Ram Offset 0x1825993e0
		Virtual Method Slot: 9

	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025986C0
		Ram Offset 0x1825998c0
		Virtual Method Slot: 10

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02598470
		Ram Offset 0x182599670
		Virtual Method Slot: 11

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02597E90
		Ram Offset 0x182599090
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
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
			Default Value: 
		Parameter 5:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02598290
		Ram Offset 0x182599490
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02598020
		Ram Offset 0x182599220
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
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02598310
		Ram Offset 0x182599510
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
			Type: System.Single
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02597F60
		Ram Offset 0x182599160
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
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025983C0
		Ram Offset 0x1825995c0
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
			Type: System.Single
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025987B0
		Ram Offset 0x1825999b0
		Virtual Method Slot: 13

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02598740
		Ram Offset 0x182599940
		Virtual Method Slot: 15

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025986D0
		Ram Offset 0x1825998d0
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
		File Offset 0x025981E0
		Ram Offset 0x1825993e0
		Virtual Method Slot: 21

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer>
		File Offset 0x025981F0
		Ram Offset 0x1825993f0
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
		File Offset 0x025981A0
		Ram Offset 0x1825993a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableFloat
			Default Value: 