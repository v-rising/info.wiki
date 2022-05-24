Type: ProjectM.ModifiablePrefabGUID:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.ModifiablePrefabGUID>
		ProjectM.IModifiable`2<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<ProjectM.PrefabGUID>
		ProjectM.IRemovableModifiable

	Field: _BaseValue
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiablePrefabGUID
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiablePrefabGUID
		File Offset 0x00DC05D0
		Ram Offset 0x180dc11d0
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
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiablePrefabGUID
		File Offset 0x00DBF240
		Ram Offset 0x180dbfe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 5

	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0077ED40
		Ram Offset 0x18077f940
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 7

	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x00DBE8C0
		Ram Offset 0x180dbf4c0
		Virtual Method Slot: 9

	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBEDB0
		Ram Offset 0x180dbf9b0
		Virtual Method Slot: 10

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC0910
		Ram Offset 0x180dc1510
		Virtual Method Slot: 11

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DC0380
		Ram Offset 0x180dc0f80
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
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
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
		File Offset 0x00DC0450
		Ram Offset 0x180dc1050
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
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DC0870
		Ram Offset 0x180dc1470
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
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x00DC0510
		Ram Offset 0x180dc1110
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
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DC07D0
		Ram Offset 0x180dc13d0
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
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DC0BE0
		Ram Offset 0x180dc17e0
		Virtual Method Slot: 13

		Parameter 0:
			Name: newValue
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DC0750
		Ram Offset 0x180dc1350
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DC0B00
		Ram Offset 0x180dc1700
		Virtual Method Slot: 15

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DC0B70
		Ram Offset 0x180dc1770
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
		File Offset 0x00DBE8C0
		Ram Offset 0x180dbf4c0
		Virtual Method Slot: 21

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer>
		File Offset 0x00DC06B0
		Ram Offset 0x180dc12b0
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
		File Offset 0x00DC0690
		Ram Offset 0x180dc1290
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiablePrefabGUID
			Default Value: 