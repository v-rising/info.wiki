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
		File Offset 0x022638C0
		Ram Offset 0x182264ac0
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02263630
		Ram Offset 0x182264830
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
		File Offset 0x02263B30
		Ram Offset 0x182264d30
		Virtual Method Slot: 65535
