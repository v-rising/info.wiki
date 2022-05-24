Type: ProjectM.ModifiableFloat3:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.ModifiableFloat3>
		ProjectM.IModifiable`2<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<Unity.Mathematics.float3>
		ProjectM.IRemovableModifiable

	Field: _BaseValue
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00DBE3C0
		Ram Offset 0x180dbefc0
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBE400
		Ram Offset 0x180dbf000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00704790
		Ram Offset 0x180705390
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableFloat3
		File Offset 0x00DBD9E0
		Ram Offset 0x180dbe5e0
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
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiableFloat3
		File Offset 0x00DBDB40
		Ram Offset 0x180dbe740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseValue
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00704790
		Ram Offset 0x180705390
		Virtual Method Slot: 5

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBE3E0
		Ram Offset 0x180dbefe0
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00DBE3C0
		Ram Offset 0x180dbefc0
		Virtual Method Slot: 7

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBE400
		Ram Offset 0x180dbf000
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x00DBDB90
		Ram Offset 0x180dbe790
		Virtual Method Slot: 9

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBE3F0
		Ram Offset 0x180dbeff0
		Virtual Method Slot: 10

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBDE50
		Ram Offset 0x180dbea50
		Virtual Method Slot: 11

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DBD760
		Ram Offset 0x180dbe360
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
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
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
		File Offset 0x00DBD840
		Ram Offset 0x180dbe440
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
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBDD90
		Ram Offset 0x180dbe990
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
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DBD910
		Ram Offset 0x180dbe510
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
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBDCD0
		Ram Offset 0x180dbe8d0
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
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBE4F0
		Ram Offset 0x180dbf0f0
		Virtual Method Slot: 13

		Parameter 0:
			Name: newValue
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBDC40
		Ram Offset 0x180dbe840
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBE480
		Ram Offset 0x180dbf080
		Virtual Method Slot: 15

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBE410
		Ram Offset 0x180dbf010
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
		File Offset 0x00DBDB90
		Ram Offset 0x180dbe790
		Virtual Method Slot: 21

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
		File Offset 0x00DBDBA0
		Ram Offset 0x180dbe7a0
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
		File Offset 0x00DBDAC0
		Ram Offset 0x180dbe6c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableFloat3
			Default Value: 