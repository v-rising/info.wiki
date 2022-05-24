Type: Unity.Physics.Authoring.BallAndSocketJoint:
	Base Class: 
		Unity.Physics.Authoring.BaseJoint

	Interfaces:

	Field: EditPivots
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AutoSetConnected
		Type: System.Boolean
		Offset in Defining Type: 0x39
		Has Default: False

	Field: PositionLocal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: PositionInConnectedEntity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x48
		Has Default: False

	Method: UpdateAuto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD7740
		Ram Offset 0x181dd8940
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD74E0
		Ram Offset 0x181dd86e0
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
		File Offset 0x01DD7CD0
		Ram Offset 0x181dd8ed0
		Virtual Method Slot: 65535
