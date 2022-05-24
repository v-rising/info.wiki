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
		File Offset 0x0479B760
		Ram Offset 0x18479c360
		Virtual Method Slot: 65535

	Method: get_worldFromA:
		Accessibility: Public
		Return Type: Unity.Mathematics.RigidTransform
		File Offset 0x0479B7A0
		Ram Offset 0x18479c3a0
		Virtual Method Slot: 65535

	Method: get_worldFromB:
		Accessibility: Public
		Return Type: Unity.Mathematics.RigidTransform
		File Offset 0x0479B9D0
		Ram Offset 0x18479c5d0
		Virtual Method Slot: 65535

	Method: get_EntityA:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_EntityA:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0195F720
		Ram Offset 0x181960320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: get_EntityB:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_EntityB:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BBB0
		Ram Offset 0x18479c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
