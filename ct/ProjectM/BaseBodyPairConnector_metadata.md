Type: Unity.Physics.Authoring.BaseBodyPairConnector:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: ConnectedBody
		Type: Unity.Physics.Authoring.PhysicsBodyAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <EntityA>k__BackingField
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <EntityB>k__BackingField
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_LocalBody:
		Accessibility: Public
		Return Type: Unity.Physics.Authoring.PhysicsBodyAuthoring
		File Offset 0x01DD7E80
		Ram Offset 0x181dd9080
		Virtual Method Slot: 65535

	Method: get_worldFromA:
		Accessibility: Public
		Return Type: Unity.Mathematics.RigidTransform
		File Offset 0x01DD7EC0
		Ram Offset 0x181dd90c0
		Virtual Method Slot: 65535

	Method: get_worldFromB:
		Accessibility: Public
		Return Type: Unity.Mathematics.RigidTransform
		File Offset 0x01DD80F0
		Ram Offset 0x181dd92f0
		Virtual Method Slot: 65535

	Method: get_EntityA:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_EntityA:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: get_EntityB:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_EntityB:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82E0
		Ram Offset 0x181dd94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
