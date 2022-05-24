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
		File Offset 0x0479B020
		Ram Offset 0x18479bc20
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479ADC0
		Ram Offset 0x18479b9c0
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
		File Offset 0x0479B5B0
		Ram Offset 0x18479c1b0
		Virtual Method Slot: 65535
