Type: ProjectM.Network.ConstantCommandMountData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Acceleration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Deceleration
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TurnRate
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MaxSpeedReverse
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DegallopSpeedThreshold
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DestroyOnCollisionSpeedThreshold
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: MaxAimAngle
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TurnRatePerSpeedCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: FrictionCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Method: FromMounter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C8020
		Ram Offset 0x1813c8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mounter
			Type: ProjectM.Mounter
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Network.ConstantCommandMountData
			Default Value: 