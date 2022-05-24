Type: ProjectM.ModifiableNetworkedEntity:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.IModifiable`2<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>
		ProjectM.IModifiableBaseMethods`1<ProjectM.NetworkedEntity>
		ProjectM.IRemovableModifiable

	Field: _BaseValue
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Value
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _Identifier
		Type: System.UInt16
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Value:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01BCBBB0
		Ram Offset 0x181bccdb0
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C9F50
		Ram Offset 0x1813cb150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01BCBBB0
		Ram Offset 0x181bccdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.ModifiableNetworkedEntity
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01B874E0
		Ram Offset 0x181b886e0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableNetworkedEntity
		File Offset 0x02599410
		Ram Offset 0x18259a610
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
		Return Type: ProjectM.ModifiableNetworkedEntity
		File Offset 0x02599590
		Ram Offset 0x18259a790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseValue
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: ProjectM.ModifiableNetworkedEntity
		File Offset 0x02599550
		Ram Offset 0x18259a750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_BaseValue:
		Accessibility: Private
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01B874E0
		Ram Offset 0x181b886e0
		Virtual Method Slot: 4

	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9F60
		Ram Offset 0x1813cb160
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01BCBBB0
		Ram Offset 0x181bccdb0
		Virtual Method Slot: 6

	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9F50
		Ram Offset 0x1813cb150
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x025974F0
		Ram Offset 0x1825986f0
		Virtual Method Slot: 8

	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02597D20
		Ram Offset 0x182598f20
		Virtual Method Slot: 9

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02599910
		Ram Offset 0x18259ab10
		Virtual Method Slot: 10

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02599330
		Ram Offset 0x18259a530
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
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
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
		File Offset 0x02599260
		Ram Offset 0x18259a460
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
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02599700
		Ram Offset 0x18259a900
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
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02599190
		Ram Offset 0x18259a390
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
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 5:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02599850
		Ram Offset 0x18259aa50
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
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02599BF0
		Ram Offset 0x18259adf0
		Virtual Method Slot: 12

		Parameter 0:
			Name: newValue
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
			Default Value: 
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025997C0
		Ram Offset 0x18259a9c0
		Virtual Method Slot: 13

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modValue
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 2:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02599B80
		Ram Offset 0x18259ad80
		Virtual Method Slot: 14

		Parameter 0:
			Name: id
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 1:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02599B10
		Ram Offset 0x18259ad10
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
		File Offset 0x025974F0
		Ram Offset 0x1825986f0
		Virtual Method Slot: 20

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>
		File Offset 0x02599660
		Ram Offset 0x18259a860
		Virtual Method Slot: 15

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 