Type: Unity.Physics.Authoring.FreeHingeJoint:
	Base Class: 
		Unity.Physics.Authoring.BallAndSocketJoint

	Interfaces:

	Field: EditAxes
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: HingeAxisLocal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: HingeAxisInConnectedEntity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x68
		Has Default: False

	Method: UpdateAuto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FA7A0
		Ram Offset 0x1848fb3a0
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FA510
		Ram Offset 0x1848fb110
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
		File Offset 0x048FAA10
		Ram Offset 0x1848fb610
		Virtual Method Slot: 65535
