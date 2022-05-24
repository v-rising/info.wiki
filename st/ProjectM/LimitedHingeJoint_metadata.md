Type: Unity.Physics.Authoring.LimitedHingeJoint:
	Base Class: 
		Unity.Physics.Authoring.FreeHingeJoint

	Interfaces:

	Field: EditLimits
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: PerpendicularAxisLocal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: PerpendicularAxisInConnectedEntity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x88
		Has Default: False

	Field: MinAngle
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: MaxAngle
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Method: UpdateAuto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E38E0
		Ram Offset 0x1849e44e0
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E3540
		Ram Offset 0x1849e4140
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
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E3CA0
		Ram Offset 0x1849e48a0
		Virtual Method Slot: 65535
