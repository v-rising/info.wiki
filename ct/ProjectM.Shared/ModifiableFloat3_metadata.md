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
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetBaseValue:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01B874E0
		Ram Offset 0x181b886e0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifiableFloat3
		File Offset 0x02597340
		Ram Offset 0x182598540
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
		File Offset 0x025974A0
		Ram Offset 0x1825986a0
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
		File Offset 0x01B874E0
		Ram Offset 0x181b886e0
		Virtual Method Slot: 5

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_BaseValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9F60
		Ram Offset 0x1813cb160
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Value:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x01BCBBB0
		Ram Offset 0x181bccdb0
		Virtual Method Slot: 7

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Value:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9F50
		Ram Offset 0x1813cb150
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Id:
		Accessibility: Private
		Return Type: System.UInt16
		File Offset 0x025974F0
		Ram Offset 0x1825986f0
		Virtual Method Slot: 9

	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Id:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02597D20
		Ram Offset 0x182598f20
		Virtual Method Slot: 10

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.UpdateCalculatedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025977B0
		Ram Offset 0x1825989b0
		Virtual Method Slot: 11

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x025970C0
		Ram Offset 0x1825982c0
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
		File Offset 0x025971A0
		Ram Offset 0x1825983a0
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
		File Offset 0x025976F0
		Ram Offset 0x1825988f0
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
		File Offset 0x02597270
		Ram Offset 0x182598470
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
		File Offset 0x02597630
		Ram Offset 0x182598830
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
		File Offset 0x02597E10
		Ram Offset 0x182599010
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
		File Offset 0x025975A0
		Ram Offset 0x1825987a0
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
		File Offset 0x02597DA0
		Ram Offset 0x182598fa0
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
		File Offset 0x02597D30
		Ram Offset 0x182598f30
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
		File Offset 0x025974F0
		Ram Offset 0x1825986f0
		Virtual Method Slot: 21

	Method: GetOrAddModificationsBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>
		File Offset 0x02597500
		Ram Offset 0x182598700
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
		File Offset 0x02597420
		Ram Offset 0x182598620
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.ModifiableFloat3
			Default Value: 