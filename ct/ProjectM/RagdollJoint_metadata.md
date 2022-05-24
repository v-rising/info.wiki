Type: Unity.Physics.Authoring.RagdollJoint:
	Base Class: 
		Unity.Physics.Authoring.BallAndSocketJoint

	Interfaces:

	Static Field: k_LatestVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: EditAxes
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: EditLimits
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: m_Version
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: TwistAxisLocal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TwistAxisInConnectedEntity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: PerpendicularAxisLocal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: PerpendicularAxisInConnectedEntity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x84
		Has Default: False

	Field: MaxConeAngle
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: MinPerpendicularAngle
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: MaxPerpendicularAngle
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: MinTwistAngle
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: MaxTwistAngle
		Type: System.Single
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: UpgradeVersionIfNecessary:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028FAD80
		Ram Offset 0x1828fbf80
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028FA710
		Ram Offset 0x1828fb910
		Virtual Method Slot: 65535

	Method: UpdateAuto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FA9C0
		Ram Offset 0x1828fbbc0
		Virtual Method Slot: 5

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FA1E0
		Ram Offset 0x1828fb3e0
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
